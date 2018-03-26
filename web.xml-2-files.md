<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xmlns="http://java.sun.com/xml/ns/javaee" 
	xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" 
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee 
	http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" 
	id="WebApp_ID" version="2.5">
 
  <display-name>JavaServerFaces</display-name>
 
  <!-- Add Support for Spring -->
  <listener>
	<listener-class>
		org.springframework.web.context.ContextLoaderListener
	</listener-class>
  </listener>
  <listener>
	<listener-class>
		org.springframework.web.context.request.RequestContextListener
	</listener-class>
  </listener>

  <!-- Change to "Production" when you are ready to deploy -->
  <context-param>
    <param-name>javax.faces.PROJECT_STAGE</param-name>
    <param-value>Development</param-value>
  </context-param>
 
  <!-- Welcome page -->
  <welcome-file-list>
    <welcome-file>default.jsf</welcome-file>
  </welcome-file-list>
 
  <!-- JSF Mapping -->
  <servlet>
    <servlet-name>facesServlet</servlet-name>
    <servlet-class>javax.faces.webapp.FacesServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>facesServlet</servlet-name>
    <url-pattern>*.jsf</url-pattern>
  </servlet-mapping>
  <servlet-mapping>
    <servlet-name>facesServlet</servlet-name>
    <url-pattern>*.xhtml</url-pattern>
  </servlet-mapping>
 
</web-app>

---------------
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="3.0" xmlns="http://java.sun.com/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd">
	<description>A simple regression test to make it easier to get your bug fixed. The only reason we need a web.xml is to set the PROJECT_STAGE to Develoment.  If you have a web.xml, then you need to map the FacesServlet.</description>
	<display-name>mojarra-regression-test</display-name>
	<!-- Spring Start -->
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>classpath*:/spring/*.xml</param-value>
	</context-param>
	<context-param>
		<param-name>javax.faces.CONFIG_FILES</param-name>
		<param-value>/WEB-INF/faces-config.xml</param-value>
	</context-param>
	<context-param>
		<description>
            Tell the runtime where we are in the project development
            lifecycle.  Valid values are: 
            Development, UnitTest, SystemTest, or Production.
            The runtime will display helpful hints to correct common mistakes
            when the value is Development.
        </description>
		<param-name>javax.faces.PROJECT_STAGE</param-name>
		<param-value>Production</param-value>
	</context-param>

	<!--Spring Security Start -->
	<filter>
		<filter-name>springSecurityFilterChain</filter-name>
		<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
	</filter>
	<filter-mapping>
		<filter-name>springSecurityFilterChain</filter-name>
		<url-pattern>/*</url-pattern>
	</filter-mapping>
	<!-- String Security End -->

	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>
	<listener>
		<listener-class>lk.inova.view.util.AppListener</listener-class>
	</listener>
	<!-- Faces Servlet -->
	<servlet>
		<servlet-name>Faces Servlet</servlet-name>
		<servlet-class>javax.faces.webapp.FacesServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>Faces Servlet</servlet-name>
		<url-pattern>*.jsf</url-pattern>
	</servlet-mapping>
	<servlet-mapping>
		<servlet-name>Faces Servlet</servlet-name>
		<url-pattern>/faces/*</url-pattern>
	</servlet-mapping>
	<welcome-file-list>
		<welcome-file>login.jsf</welcome-file>
	</welcome-file-list>
	<error-page>
		<error-code>400</error-code>
		<location>/error-pages/400.jsf</location>
	</error-page>
	<error-page>
		<error-code>401</error-code>
		<location>/error-pages/401.jsf</location>
	</error-page>
	<error-page>
		<error-code>403</error-code>
		<location>/error-pages/403.jsf</location>
	</error-page>
	<error-page>
		<error-code>404</error-code>
		<location>/error-pages/404.jsf</location>
	</error-page>
	<!-- <error-page>
		<exception-type>java.lang.NoClassDefFoundError</exception-type>
		<location>/error-pages/404.jsf</location>
	</error-page> -->
	<error-page>
		<exception-type>javax.faces.el.EvaluationException</exception-type>
		<location>/error-pages/500.jsf</location>
	</error-page>
	<error-page>
		<exception-type>javax.faces.FacesException</exception-type>
		<location>/error-pages/500.jsf</location>
	</error-page>
	<error-page>
		<exception-type>javax.el.ELException</exception-type>
		<location>/error-pages/500.jsf</location>
	</error-page>
	<error-page>
		<exception-type>javax.servlet.ServletException</exception-type>
		<location>/error-pages/500.jsf</location>
	</error-page>
	<error-page>
		<exception-type>java.lang.NullPointerException</exception-type>
		<location>/error-pages/500.jsf</location>
	</error-page>
	<error-page>
		<exception-type>java.lang.StringIndexOutOfBoundsException</exception-type>
		<location>/error-pages/404_error.jsf</location>
	</error-page>
	<error-page>
		<error-code>503</error-code>
		<location>/error-pages/503.jsf</location>
	</error-page>
	<error-page>
		<error-code>504</error-code>
		<location>/error-pages/504.jsf</location>
	</error-page>
	<error-page>
		<exception-type>com.icesoft.faces.webapp.http.core.SessionExpiredException</exception-type>
		<location>/login.jsf</location>
	</error-page>
	<error-page>
		<exception-type>lk.inova.common.exception.AlreadyLoggedInException</exception-type>
		<location>/error-pages/inv_alreadyLoggedInError.jsf</location>
	</error-page>
	<error-page>
		<exception-type>lk.inova.common.exception.WalletRequiresException</exception-type>
		<location>/error-pages/inv_walletRequiresError.jsf</location>
	</error-page>
	<context-param>
		<param-name>com.icesoft.faces.connectionLostRedirectURI</param-name>
		<param-value>'login.jsf'</param-value>
	</context-param>
	<!-- Spring End -->
	<!-- Spring Rest Start -->
	<servlet>
		<servlet-name>dispatcher</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>classpath:rest-servlet.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>dispatcher</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
	<!-- Spring Rest End -->
</web-app>
