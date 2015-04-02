## Aperte-Reports integration ##
Apart from usage as standalone application, components of Aperte Reports can be also integrated in other applications. This page describes various available integration types.

### Aperte Reports components ###
Aperte-Reports consists of couple of modules. Each of them is responsible for specific tasks:
  * **backbone** - MDB definitions for report generation requests (background orders, cyclic reports), cyclic reports scheduler
  * **common** - Wrapper objects, exceptions, common text/time/class utils, XML transformation utils for storing report parameters in portlet prefreneces, other various utils
  * **engine** - Jasper Reports engine, module which depends only on common module and is responsible for handling low-level (from application's point of view) report generation
  * **model** - Object model with Hibernate annotations
  * **dao** - DAO objects based on Hibernate
  * **aperte-reports-ui** - Vaadin user interface that connects all other modules
  * **aperte-reports-ws** - Spring-based report generator web service
    * **ws-client** - Embeddable web service client based on Spring's WebServiceTemplate
    * **ws-endpoint** - The server endpoint module. Resulting web application deploys an endpoint that processes report requests.
    * **ws-utils** - General web service utils

### Integration as a library ###
Basic integration model of Aperte Reports integration assumes usage of Jasper report generation engine as a simple java library.
To use this module one needs to add a maven dependency for the module to the application’s **pom.xml**:
```
<dependency>
  <groupId>org.apertereports</groupId>
  <artifactId>engine</artifactId>
  <version>2.0</version>
</dependency>
```

To use an engine in external code, simply create an instance of **`ReportMaster`** class passing a JRXML report template as a parameter:
```
String reportSource = loadReportSource(reportId);
ReportMaster reportMaster = new ReportMaster(reportSource, reportId);
```
The **`loadReportSource(Integer reportId)`** method is a custom method of an external application that loads a report source (either from a file, database or elsewhere). As the instance of **`ReportMaster`** is being created it compiles the report unless a report of the same id is found in an internal cache. To omit the cache simply pass null for the report id or use another constructor that takes only the report source.
```
ReportMaster reportMaster = new ReportMaster(reportSource, null);
```
To generate a parameterized report simply invoke the generateAndExportReport method. Let us take a look at the following example:
```
ReportMaster reportMaster = new ReportMaster(new String(report.getContent()), report.getId(),
              new EmptySubreportProvider());
Map<String, String> parameters = parametersComponent.collectParametersValues();
byte[] data = reportMaster.generateAndExportReport(parameters, "PDF",
              ConfigurationCache.getConfiguration());
```
The code above creates a new instance of **`ReportMaster`** for JRXML data fetched from database. After that it collects parameter values from GUI and exports the report to PDF format. The configuration parameters should contain **`jasper_reports.character_encoding`** - this is essential since Jasper requires a declaration of the output encoding. No other parameters are supported at the moment.


### Web service integration ###
In loose-coupled integration model, application communicates through web services protocol with remotely deployed Aperte’s module. AperteReports comes with a ready-made module meant to integrate the report generation ability in various remote applications. The **`aperte-reports-ws`** module contains an endpoint definition, that can be built and deployed elsewhere and a stub web service client embeddable in a client application.

**The client**

To use the client in your application the following dependency should be added:
```
<dependency>
  <groupId>org.apertereports</groupId>
  <artifactId>ws-client</artifactId>
  <version>2.0</version>
</dependency>
```

Next we should add the Spring bean definition to our application:

```
<beans>
    <bean id="webServiceClient" class="org.apertereports.ws.client.ReportGeneratorWebServiceClient">
        <constructor-arg ref="messageFactory"/>
        <constructor-arg ref="marshaller"/>
        <property name="enableLogging" value="false"/>
    </bean>

    <bean id="messageFactory" class="org.springframework.ws.soap.saaj.SaajSoapMessageFactory"/>

    <bean id="marshaller" class="org.apertereports.ws.utils.ClasspathScanningJAXB2Marshaller">
        <property name="basePackage" value="pl.net.bluesoft.rnd.apertereports.common.xml.ws"/>
        <property name="mtomEnabled" value="true"/>
    </bean>
</beans>
```
Now let's consider that the report generator web service URI is stored somewhere in database or properties file. The following code can be used to access the web service bean:
```
ReportGeneratorWebServiceClient client = applicationContext.getBean(ReportGeneratorWebServiceClient.class);
// suppose we keep the URI in database under 'report.generator.webservice.uri' key
String webServiceUri = configurationDao.get("report.generator.webservice.uri");
client.setDefaultUri(webServiceUri);
The client is now ready to be used. We form a report request like this:
GenerateReportRequest request = new GenerateReportRequest();
ReportData reportData = new ReportData();
reportData.setFormat("PDF");
reportData.setId(reportId); // can be, for instance, an entity id
reportData.setName("Hello World"); // is displayed when something goes wrong
reportData.setCharacterEncoding("UTF-8");

byte[] source = loadReportSource(reportId); // the JRXML source loaded from somewhere
// the source should be wrapped in a `DataHandler` instance
reportData.setSource(ReportGeneratorUtils.wrapBytesInDataHandler(source, "text/html"));

request.setReportData(reportData);
// the exact invocation of our webservice
GenerateReportResponse response = client.requestGenerateReport(request);
// transform a `DataHandler` to bytes
byte[] result = ReportGeneratorUtils.unwrapDataHandler(response.getContent());
```

**The endpoint**

The configuration of the endpoint is located in **`webapp/WEB-INF/endpoint-servlet.xml`**. Once the resulting war is deployed the endpoint listens to requests on **`/AperteReportsService/`** URI according to the configuration.


For example, if we deploy the **`aperte-reports-ws-endpoint.war`** on Tomcat that listens on port 8080 on localhost, the full path of the webservice would be
```
http://localhost:8080/aperte-reports-ws-endpoint/AperteReportsService/reportGenerator.wsdl
```
This location should be passed to the **`ReportGeneratorWebServiceClient`** instance as default URI.
The endpoint accepts requests of **`GenerateReportRequest`** type. Fields of this class are described in table **Contents of `GenerateReportRequest` class** below:

**Contents of `GenerateReportRequest` class**

| **Field name** | **Description** |
|:---------------|:----------------|
| id | Report identifier. Used by the **`ReportCache`**. |
| source | Report JRXML source. The binary array should be transformed into an appropriate `DataHandler` instance |
| format | Report format (i.e. HTML, PDF) |
| name | Name of the report |
| locale | Locale string of the report (i.e. en\_EN) |
| dataSource | JNDI name of the report data source. The datasource is retrieved from the initial context by the endpoint. |
| characterEncoding | Report character encoding |
| exporterParameters | Custom exporter parameters |
| reportParameters | Actual report parameters |



Each report parameter has a key and a value. The value is of **`byte[]`** type which means it can be a serialized object. The data is then converted to input streams used by Jasper Reports.
The exporter parameters act as optional configuration settings. Since Jasper Reports uses static final fields for this, a single exporter parameter is identified by a pair of a class name and a static field name as well as the value of this parameter. For example:
```
// we want to use JRXlsExporterParameter.IGNORE_PAGE_MARGINS setting
ReportExporterParameter param = new ReportExporterParameter();
param.setClassName(JRXlsExporterParameter.class.getName());
param.setFieldName("IGNORE_PAGE_MARGINS");
param.setValue("true");
```