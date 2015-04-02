## Introduction ##

**Aperte Cyclic Reports** portlet provides a possibility to automate report generation in periodic manner. Report generated in that way will be sent to provided email address according to _When_ expression and will be available to preview also on the background reports list.

Please note that cyclic reports use background report generation feature and require configured JMS provider in order to work and configured Mail Session to send emails. For JMS and SMTP configuration refer to  [AdvancedInstallationGuide#JNDI\_Configuration](AdvancedInstallationGuide#JNDI_Configuration.md)

Useful utility for creating desired Cron Expression is available at http://www.cronmaker.com/


## Defining cyclic report ##

To define new cyclic report, just click _Add_ button:

![http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic_add.png](http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic_add.png)

Panel for new cyclic report appears:

![http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic_edit.png](http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic_edit.png)

In the edit view one can configure:
  * Report
  * Format of the generated report
  * Recipient's email
  * When expression in [Cron format](http://www.quartz-scheduler.org/docs/tutorial/TutorialLesson06.html)
  * Description - useful to distinct similar cyclic reports

After clicking _Save_ button, cyclic report definition will switch to _View_ mode.

New cyclic reports are disabled by defualt (report name is greyed), so click _Enable_ link to schedule it.

![http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic.png](http://wiki.aperte-reports.googlecode.com/git/img/tutorial/cyclic.png)