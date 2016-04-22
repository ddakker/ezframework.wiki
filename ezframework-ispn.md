소스로직은 [[ezframework-ehcache]] 와 완전 동일하게 가져갈 수 있다.
설정 변경만으로 전환 및 동시 사용 가능하다.

다만 캐쉬명의 경우 프로젝트소스상에서 생성하지 않고, 서버 레벨에서 생성한 캐쉬명을 사용한다.

### 설정
> context-cache.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:cache="http://www.springframework.org/schema/cache"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    					http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    					http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

	<!-- <import resource="classpath:config/cache/cache-ehcache.xml" /> -->
	<import resource="classpath:config/cache/cache-ispn.xml" />

	<cache:annotation-driven />

	<bean id="cacheManager" class="org.springframework.cache.support.CompositeCacheManager">
		<property name="cacheManagers">
			<list>
				<!-- <ref bean="ehCacheManager" /> -->
				<ref bean="ispnCacheManager" />
			</list>
		</property>
		<!-- <property name="addNoOpCache" value="true" /> -->
	</bean>
</beans>
```

> cache-ispn.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:util="http://www.springframework.org/schema/util"
    xmlns:context="http://www.springframework.org/schema/context"
    xmlns:cache="http://www.springframework.org/schema/cache"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    					http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    					http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
    					http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

	<util:properties id="hotrod" location="classpath:properties/hotrod.properties" />

	<!-- cacheManager 명칭 중요!! 다르게 하고 싶으면 <cache:annotation-driven cache-manager 속성에 지정 -->
	<bean id="ispnCacheManager" class="org.infinispan.spring.provider.SpringRemoteCacheManagerFactoryBean">
		<property name="configurationProperties" ref="hotrod" />
	</bean>

	<bean id="testCache" class="com.ezwel.core.ispn.IspnCache">
	    <constructor-arg name="cacheManager" ref="ispnCacheManager" />
	    <constructor-arg name="cacheName" value="TEST_CACHE" />
	</bean>
</beans>
```

### 의존성
  * [[ezframework-web]]