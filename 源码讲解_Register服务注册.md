服务注册，即Eureka Client向Eureka Server提交自己的服务信息，包括IP地址、端口、service ID等信息。如果Eureka Client没有写service ID，则默认为 ${spring.application.name}。

  服务注册其实很简单，在Eureka Client启动的时候，将自身的服务的信息发送到Eureka Server。现在来简单的阅读下源码。在Maven的依赖包下，找到eureka-client-1.6.2.jar包。在com.netflix.discovery包下有个DiscoveryClient类，该类包含了Eureka Client向Eureka Server的相关方法。其中DiscoveryClient实现了EurekaClient接口，并且它是一个单例模式，而EurekaClient继承了LookupService接口。它们之间的关系如图所示。
![这里写图片描述](http://img.blog.csdn.net/20170611110916402?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvZm9yZXpw/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
  

  在DiscoveryClient类有一个服务注册的方法register()，该方法是通过Http请求向Eureka Client注册。其代码如下：

      boolean register() throws Throwable {
              logger.info(PREFIX + appPathIdentifier + ": registering service...");
              EurekaHttpResponse<Void> httpResponse;
              try {
                  httpResponse = eurekaTransport.registrationClient.register(instanceInfo);
              } catch (Exception e) {
                  logger.warn("{} - registration failed {}", PREFIX + appPathIdentifier, e.getMessage(), e);
                  throw e;
              }
              if (logger.isInfoEnabled()) {
                  logger.info("{} - registration status: {}", PREFIX + appPathIdentifier, httpResponse.getStatusCode());
              }
              return httpResponse.getStatusCode() == 204;
          }

  在DiscoveryClient类继续追踪register()方法，它被InstanceInfoReplicator 类的run()方法调用，其中InstanceInfoReplicator实现了Runnable接口，run()方法代码如下：

       public void run() {
              try {
                  discoveryClient.refreshInstanceInfo();
    
                  Long dirtyTimestamp = instanceInfo.isDirtyWithTime();
                  if (dirtyTimestamp != null) {
                      discoveryClient.register();
                      instanceInfo.unsetIsDirty(dirtyTimestamp);
                  }
              } catch (Throwable t) {
                  logger.warn("There was a problem with the instance info replicator", t);
              } finally {
                  Future next = scheduler.schedule(this, replicationIntervalSeconds, TimeUnit.SECONDS);
                  scheduledPeriodicRef.set(next);
              }
          }

  而InstanceInfoReplicator类是在DiscoveryClient初始化过程中使用的，其中有一个initScheduledTasks()方法。该方法主要开启了获取服务注册列表的信息，如果需要向Eureka Server注册，则开启注册，同时开启了定时向Eureka Server服务续约的定时任务，具体代码如下：

      private void initScheduledTasks() {
             ...//省略了任务调度获取注册列表的代码
              if (clientConfig.shouldRegisterWithEureka()) {
               ... 
                  // Heartbeat timer
                  scheduler.schedule(
                          new TimedSupervisorTask(
                                  "heartbeat",
                                  scheduler,
                                  heartbeatExecutor,
                                  renewalIntervalInSecs,
                                  TimeUnit.SECONDS,
                                  expBackOffBound,
                                  new HeartbeatThread()
                          ),
                          renewalIntervalInSecs, TimeUnit.SECONDS);
    
                  // InstanceInfo replicator
                  instanceInfoReplicator = new InstanceInfoReplicator(
                          this,
                          instanceInfo,
                          clientConfig.getInstanceInfoReplicationIntervalSeconds(),
                          2); // burstSize
    
                  statusChangeListener = new ApplicationInfoManager.StatusChangeListener() {
                      @Override
                      public String getId() {
                          return "statusChangeListener";
                      }
    
                      @Override
                      public void notify(StatusChangeEvent statusChangeEvent) {
    
                          instanceInfoReplicator.onDemandUpdate();
                      }
                  };
                ...
          }

  然后在来看Eureka server端的代码，在Maven的eureka-core:1.6.2的jar包下。打开com.netflix.eureka包，很轻松的就发现了又一个EurekaBootStrap的类，BootStrapContext具有最先初始化的权限，所以先看这个类。

      protected void initEurekaServerContext() throws Exception {
    
       ...//省略代码
         PeerAwareInstanceRegistry registry;
              if (isAws(applicationInfoManager.getInfo())) {
                 ...//省略代码，如果是AWS的代码
              } else {
                  registry = new PeerAwareInstanceRegistryImpl(
                          eurekaServerConfig,
                          eurekaClient.getEurekaClientConfig(),
                          serverCodecs,
                          eurekaClient
                  );
              }
    
              PeerEurekaNodes peerEurekaNodes = getPeerEurekaNodes(
                      registry,
                      eurekaServerConfig,
                      eurekaClient.getEurekaClientConfig(),
                      serverCodecs,
                      applicationInfoManager
              );
       }

  其中PeerAwareInstanceRegistryImpl和PeerEurekaNodes两个类看其命名，应该和服务注册以及Eureka Server高可用有关。先追踪PeerAwareInstanceRegistryImpl类，在该类有个register()方法，该方法提供了注册，并且将注册后信息同步到其他的Eureka Server服务。代码如下：

      public void register(final InstanceInfo info, final boolean isReplication) {
              int leaseDuration = Lease.DEFAULT_DURATION_IN_SECS;
              if (info.getLeaseInfo() != null && info.getLeaseInfo().getDurationInSecs() > 0) {
                  leaseDuration = info.getLeaseInfo().getDurationInSecs();
              }
              super.register(info, leaseDuration, isReplication);
              replicateToPeers(Action.Register, info.getAppName(), info.getId(), info, null, isReplication);
          }

  其中 super.register(info, leaseDuration, isReplication)方法，点击进去到子类AbstractInstanceRegistry可以发现更多细节，其中注册列表的信息被保存在一个Map中。replicateToPeers()方法，即同步到其他Eureka Server的其他Peers节点，追踪代码，发现它会遍历循环向所有的Peers节点注册，最终执行类PeerEurekaNodes的register()方法，该方法通过执行一个任务向其他节点同步该注册信息，代码如下：

        public void register(final InstanceInfo info) throws Exception {
              long expiryTime = System.currentTimeMillis() + getLeaseRenewalOf(info);
              batchingDispatcher.process(
                      taskId("register", info),
                      new InstanceReplicationTask(targetHost, Action.Register, info, null, true) {
                          public EurekaHttpResponse<Void> execute() {
                              return replicationClient.register(info);
                          }
                      },
                      expiryTime
              );
          }

  经过一系列的源码追踪，可以发现PeerAwareInstanceRegistryImpl的register()方法实现了服务的注册，并且向其他Eureka Server的Peer节点同步了该注册信息，那么register()方法被谁调用了呢？之前在Eureka Client的分析可以知道，Eureka Client是通过 http来向Eureka Server注册的，那么Eureka Server肯定会提供一个注册的接口给Eureka Client调用，那么PeerAwareInstanceRegistryImpl的register()方法肯定最终会被暴露的Http接口所调用。在Idea开发工具，按住alt+鼠标左键，可以很快定位到ApplicationResource类的addInstance ()方法，即服务注册的接口，其代码如下：

      @POST
          @Consumes({"application/json", "application/xml"})
          public Response addInstance(InstanceInfo info,
                                      @HeaderParam(PeerEurekaNode.HEADER_REPLICATION) String isReplication) {
    
          ...//省略代码                 
                     registry.register(info, "true".equals(isReplication));
              return Response.status(204).build();  // 204 to be backwards compatible
          }


