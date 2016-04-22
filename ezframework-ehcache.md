설정 변경만으로 전환 및 동시 사용 가능하다.

### 설정
>context-cache.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:cache="http://www.springframework.org/schema/cache"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    					http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    					http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

	<import resource="cache-ehcache.xml" />
	<!--<import resource="cache-ispn.xml" />-->

	<cache:annotation-driven />

	<bean id="cacheManager" class="org.springframework.cache.support.CompositeCacheManager">
		<property name="cacheManagers">
			<list>
				<ref bean="ehCacheManager" />
				<!--<ref bean="ispnCacheManager" />-->
			</list>
		</property>
		<!-- <property name="addNoOpCache" value="true" /> -->
	</bean>
</beans>
```

> cache-ehcache.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xmlns:cache="http://www.springframework.org/schema/cache"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    					http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    					http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

	<!-- cacheManager 명칭 중요!! 다르게 하고 싶으면 <cache:annotation-driven cache-manager 속성에 지정 -->
    <bean id="ehCacheManager" class="org.springframework.cache.ehcache.EhCacheCacheManager">
        <property name="cacheManager">
            <bean class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
                <property name="configLocation" value="classpath:config/cache/ehcache.xml"></property>
            </bean>
        </property>
    </bean>

    <bean id="eCacheEvent" class="org.ezdevgroup.ezframework.ehcache.EhCache<T>">
	    <constructor-arg name="cacheManager" ref="ehCacheManager" />
	    <constructor-arg name="cacheName" value="EVENT" />
	</bean>

	<bean id="eCacheBanner" class="org.ezdevgroup.ezframework.ehcache.EhCache<T>">
	    <constructor-arg name="cacheManager" ref="ehCacheManager" />
	    <constructor-arg name="cacheName" value="BANNER" />
	</bean>
</beans>
```

> ehcache.xml

```xml
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="http://ehcache.org/ehcache.xsd" updateCheck="false">
    <diskStore path="java.io.tmpdir" />

    <defaultCache
        maxElementsInMemory="50000"
        eternal="false"
        timeToIdleSeconds="300"
        timeToLiveSeconds="600"
        overflowToDisk="false"
        diskPersistent="false"
        diskExpiryThreadIntervalSeconds="120"
        memoryStoreEvictionPolicy="LRU">
    </defaultCache>

    <cache name="EVENT"
        maxElementsInMemory="10000"
        eternal="false"
        timeToIdleSeconds="0"
        timeToLiveSeconds="600"
        overflowToDisk="false"
        diskPersistent="false"
        diskExpiryThreadIntervalSeconds="120"
        memoryStoreEvictionPolicy="LRU">
    </cache>

    <cache name="BANNER"
        maxElementsInMemory="10000"
        eternal="false"
        timeToIdleSeconds="0"
        timeToLiveSeconds="60"
        overflowToDisk="false"
        diskPersistent="false"
        diskExpiryThreadIntervalSeconds="120"
        memoryStoreEvictionPolicy="LRU">
    </cache>
</ehcache>
```

데이터는 Object로도 사용 할 수 있지만, 해당 업무에 따라서 제너릭 하게 구성하여 사용하면 좋습니다.
### 사용 예제

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = {
		"classpath*:config/spring/context-common.xml",
		"classpath*:config/spring/context-cache.xml",
		"classpath*:config/spring/context-datasource.xml"
})
public class RedisTestCase {
    @Resource Cache<String> cacheEvent;
    @Resource Cache<User> cacheBanner;
    
    @Resource AuthService authService;


    @Test
    public void testKeyValue() {
    	User user = new User();
		user.setUserNm("ddakker");

		cacheEvent.put("a", "zzz");
		String a = cacheEvent.get("a");
		System.out.println("a: " + a);

		cacheBanner.put("user", user);
		User resultUser = cacheBanner.get("user");
		System.out.println("user: " + resultUser);
    }

}

@Test
public void testAnnotation() {
    // DB 쿼리 호출
    List<Auth> authList = authService.getList();
    System.out.println("authList: " + authList);

    // DB 쿼리 호출 않음
    authList = authService.getList();
    System.out.println("authList: " + authList);

    Auth auth = new Auth();
    auth.setSearchKey("AUTH_CD");
    auth.setSearchKwd("ROLE_USER");

    // DB 쿼리 호출
    authList = authService.getList(auth);
    System.out.println("authList user: " + authList);

    // DB 쿼리 호출 않음
    authList = authService.getList(auth);
    System.out.println("authList user: " + authList);
}
```


```java
@Service
public class AuthService {
	@javax.annotation.Resource AuthMapper authMapper;

	@Cacheable(value="BANNER")
	public List<Auth> getList() {
		return authMapper.getList(new Auth());
	}

	@Cacheable(value="EVENT")
	public List<Auth> getList(Auth authVo) {
		return authMapper.getList(authVo);
	}
}
```

### 의존성
  * [[ezframework-web]]