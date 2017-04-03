Welcome to the HubLink wiki!


## Documentation
You can find here some documtation about this project and its usage. Documentation is always in progress so don't worry to open a issue to ask or report something.

## Server side:

First step is to setup the environment.This can be done in windows or linux enviroment as well.
 
 * [[ Configure your HubLink server (windows)|install-and-configure-wlog-server]]
 * [[ Configure your HubLink server (Linux)|install-and-configure-wlog-linux]]

Second step is to configure application 

 * [[Install HubLink server (multiple database supported)| Setup-HubLink-Log-Server]]

## Client Side:

### Agent based solution
Installing an agent that monitor some log file you do not need to change anything into your application. Here some options:

   * [[Agent integration using nxlog|wlog-nxlog-integration-using-agent]]

### .Net
All .Net solution  are covered by [HubLink.Net](https://github.com/arduosoft/HubLink.Net)  project.

 * [Integrate HubLink in your application using Nlog](https://github.com/arduosoft/HubLink.Net/wiki/integrate-HubLink-using-nlog)
 * [Integrate HubLink in your application using log4net](https://github.com/arduosoft/HubLink.Net/wiki/integrate-HubLink-using-log4net)

### Agent Based Solutions
 * [[Integrate HubLink in your application with custom access|integrate-wlog-with-custom-access]]

### PHP
There isn't any logger for PHP, yet. We are planning to implement following appenders:

  * Monolog appender
  * [Wordpress plugin to log into HubLink](https://github.com/arduosoft/wlog.wordpress) 
  * Drupal log integration

It is easy to implement a Monolog logger,just follow this [guide](https://github.com/Seldaek/monolog/blob/master/doc/04-extending.md). If you need to implement it please add an issues, we will support you to develop the appender.


### Java
Logging in java is quite easy using log4j framework. We are planing to implement an appender for it, but rightnow there isn't something ready. You can write your own appender simply by following this [tutorial](http://www.wideskills.com/log4j-tutorial/10-custom-appender-and-layout-in-log4j)