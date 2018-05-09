服务续约和服务注册非常类似，通过之前的分析可以知道，服务注册在Eureka Client程序启动之后开启，并同时开启服务续约的定时任务。在eureka-client-1.6.2.jar的DiscoveryClient的类下有renew()方法，其代码如下：

        /**
           * Renew with the eureka service by making the appropriate REST call
           */
          boolean renew() {
              EurekaHttpResponse<InstanceInfo> httpResponse;
              try {
                  httpResponse = eurekaTransport.registrationClient.sendHeartBeat(instanceInfo.getAppName(), instanceInfo.getId(), instanceInfo, null);
                  logger.debug("{} - Heartbeat status: {}", PREFIX + appPathIdentifier, httpResponse.getStatusCode());
                  if (httpResponse.getStatusCode() == 404) {
                      REREGISTER_COUNTER.increment();
                      logger.info("{} - Re-registering apps/{}", PREFIX + appPathIdentifier, instanceInfo.getAppName());
                      return register();
                  }
                  return httpResponse.getStatusCode() == 200;
              } catch (Throwable e) {
                  logger.error("{} - was unable to send heartbeat!", PREFIX + appPathIdentifier, e);
                  return false;
              }
          }

  另外服务端的续约接口在eureka-core:1.6.2.jar的 com.netflix.eureka包下的InstanceResource类下，接口方法为renewLease()，它是REST接口。为了减少类篇幅，省略了大部分代码的展示。其中有个registry.renew()方法，即服务续约，代码如下:

      @PUT
      public Response renewLease(...参数省略）{
           ...  代码省略
          boolean isSuccess=registry.renew(app.getName(),id, isFromReplicaNode);
             ...  代码省略
       }
      

  读者可以跟踪registry.renew的代码一直深入研究。在这里就不再多讲述。另外服务续约有2个参数是可以配置，即Eureka Client发送续约心跳的时间参数和Eureka Server在多长时间内没有收到心跳将实例剔除的时间参数，在默认的情况下这两个参数分别为30秒和90秒，官方给的建议是不要修改，如果有特殊要求还是可以调整的，只需要分别在Eureka Client和Eureka Server修改以下参数：

      eureka.instance.leaseRenewalIntervalInSeconds
      eureka.instance.leaseExpirationDurationInSeconds

  最后，服务注册列表的获取、服务下线和服务剔除就不在这里进行源码跟踪解读，因为和服务注册和续约类似，有兴趣的朋友可以自己看下源码，深入理解。总的来说，通过读源码，可以发现，整体架构与前面小节的eureka 的高可用架构图完全一致。


