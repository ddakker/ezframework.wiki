### 설정
> context-mq.xml
```xml
<beans xmlns="http://www.springframework.org/schema/beans" 
	   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	   xmlns:rabbit="http://www.springframework.org/schema/rabbit" 
	   xsi:schemaLocation="http://www.springframework.org/schema/rabbit
						   http://www.springframework.org/schema/rabbit/spring-rabbit-1.0.xsd
						   http://www.springframework.org/schema/beans
						   http://www.springframework.org/schema/beans/spring-beans.xsd">

	<bean id="connectionFactory" class="org.springframework.amqp.rabbit.connection.CachingConnectionFactory">
		<property name="addresses" value="${rabbitmq.host}" />
		<property name="username" value="${rabbitmq.username}" />
		<property name="password" value="${rabbitmq.password}" />
		<property name="virtualHost" value="${rabbitmq.virtualHost}" />
		<property name="channelCacheSize" value="25" />
	</bean>
	
	<rabbit:template id="amqpTemplate" connection-factory="connectionFactory" />
	
	<rabbit:admin connection-factory="connectionFactory" />

    <rabbit:queue name="sms" />

	<bean id="smsListener" 	class="com.ezwel.sample.service.mq.listener.ezwelmind.SmsListener" />
	
	<rabbit:listener-container connection-factory="connectionFactory">
		<rabbit:listener queues="sms" 		ref="smsListener" />
	</rabbit:listener-container>

</beans>
<!--
global-properties.xml

	<entry key="rabbitmq.host">192.168.110.146:5673,192.168.110.147:5673,192.168.110.146:5672,192.168.110.147:5672</entry><!-- 그 이외 192.168.112.21:5673,192.168.112.22:5673 -->
	<entry key="rabbitmq.username">ezwel</entry>
	<entry key="rabbitmq.password">ezwel</entry>
	<entry key="rabbitmq.virtualHost">ezwelmind</entry>
-->
```

### 예제

#### Sender
```java
import javax.annotation.Resource;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = { "classpath*:config/spring/context-*.xml" })
public class RabbitMqSpringTest {
	private static Logger log = LoggerFactory.getLogger(RabbitMqSpringTest.class);
	
	@Resource
	RabbitTemplate amqpTemplate;
	
	@Test
	public void test_sender() {
		try {
			String queueName = "sms";
			String msg = "내용이다~~";
			amqpTemplate.convertAndSend(queueName, msg);
		} catch (Exception e) {
			log.error("e: {}",e.toString());
		}
	}
}
```

#### receiver
```java
import org.springframework.amqp.core.Message;
import org.springframework.amqp.core.MessageListener;

public class SmsListener implements MessageListener {

	@Override
	public void onMessage(Message message) {
		System.out.println("message: " + message);
		System.out.println("message: " + new String(message.getBody()));
		// message: (Body:'내용이다~~'MessageProperties [headers={}, timestamp=null, messageId=null, userId=null, appId=null, clusterId=null, type=null, correlationId=null, replyTo=null, contentType=text/plain, contentEncoding=UTF-8, contentLength=0, deliveryMode=PERSISTENT, expiration=null, priority=0, redelivered=false, receivedExchange=, receivedRoutingKey=sms, deliveryTag=1, messageCount=0])
		// message: 내용이다~~
	}
}
```


