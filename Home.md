Welcome to the Github wiki!
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:util="http://www.springframework.org/schema/util"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.1.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.1.xsd
		http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-4.1.xsd">
 
 <context:property-placeholder location="classpath*:/inv-database.properties" order="1" ignore-unresolvable="true" />
 
<!--   <context:property-placeholder
		location="classpath*:/app-config-service.properties" order="2"
		ignore-unresolvable="true" /> -->
<bean id="cryptoAdminBean" class="lk.inova.model.util.CryptoBean"
		init-method="init">
		<property name="url" value="${jdbc.url}" />
		<property name="urlEncrypted" value="${jdbc.url.encrypted}" />

		<property name="username" value="${jdbc.username}" />
		<property name="usernameEncrypted" value="${jdbc.username.encrypted}" />

		<property name="password" value="${jdbc.password}" />
		<property name="passwordEncrypted" value="${jdbc.password.encrypted}" />
	</bean>
	<!-- <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"
		init-method="init">
		<property name="driverClassName" value="${jdbc.driverClassName}" />
		<property name="url" value="${jdbc.url}" />
		<property name="username" value="${jdbc.username}" />
		<property name="password" value="${jdbc.password}" />

	</bean> -->

	<bean id="sessionFactory"
		class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">

		<property name="hibernateProperties">
			<props>
				<prop key="hibernate.dialect">${jdbc.hibernate.dialect}</prop>
				<prop key="hibernate.show_sql">${jdbc.hibernate.show_sql}</prop>
				<prop key="hibernate.connection.driver_class">${jdbc.driverClassName}</prop>
				<prop key="hibernate.connection.url">#{cryptoAdminBean.url}</prop>
				<prop key="hibernate.connection.username">#{cryptoAdminBean.username}</prop>
				<prop key="hibernate.connection.password">#{cryptoAdminBean.password}</prop>
				
				<prop key="hibernate.default_schema">#{cryptoAdminBean.username}</prop>

				<!-- <prop key="hibernate.max_fetch_depth">0</prop> -->

				<prop key="hibernate.connection.provider_class">org.hibernate.connection.C3P0ConnectionProvider
				</prop>

				<!-- Minimum number of JDBC connections in the pool. Hibernate default: 
					1 -->
				<prop key="hibernate.c3p0.min_size">5</prop>
				<!-- Maximum number of JDBC connections in the pool. Hibernate default: 
					100 -->
				<prop key="hibernate.c3p0.max_size">20</prop>
				<!-- When an idle connection is removed from the pool (in second). Hibernate 
					default: 0, never expire. -->
				<prop key="hibernate.c3p0.timeout">300</prop>
				<!-- Number of prepared statements will be cached. Increase performance. 
					Hibernate default: 0 , caching is disable. -->
				<prop key="hibernate.c3p0.max_statements">50</prop>
				<!-- idle time in seconds before a connection is automatically validated. 
					Hibernate default: 0 -->
				<prop key="hibernate.c3p0.idle_test_period">1800</prop>
 				<prop key="hibernate.hbm2ddl.auto">update</prop>
				<!-- <prop key="hibernate.connection.characterEncoding">UTF-8</prop> -->
				<!-- <prop key="hibernate.connection.useUnicode">true</prop> -->

			</props>
		</property>

		<property name="annotatedClasses">
			<list>
				<value>lk.inova.common.entity.Function</value>

			</list>
		</property>
		</bean>
<!-- <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">  
<property name="dataSource" ref="dataSource"></property>  
</bean> -->
</beans>