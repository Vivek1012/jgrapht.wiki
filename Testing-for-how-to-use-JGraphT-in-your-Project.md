### work in progress by vivek talreja ###

This tutorial explains How to use JGraphT in your projects such that you can create graphs based on: Strings, URLs, XML documents, etc. You can even create graphs of graphs! First, follow the General Instructions. Then follow the guidelines for the IDE of your choice.

## General Instructions ##

To use JGraphT in your projects there are two downloads:

* Windows-based systems - [jgrapht-1.1.0.zip](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.zip?download)
* Linux/Unix-based systems - [jgrapht-1.1.0.tar.gz](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.tar.gz?download)

The downloads contain identical Java source code and a README.md file to help you to get started. Starting with version 1.0.0, JDK 1.8 is required at a minimum (earlier versions with less functionality can be used on older JDK's/JRE's).

The JavaDoc files are available online. They are also included in the downloads so you can view them locally.

After downloading the latest version of JGraphT, unzip the compressed file whereever you want to and there after follow the instructions for your specific IDE:

* [Eclipse](#developing-using-eclipse)
* [Intellij IDEA](#developing-using-intellij-idea)
* [Netbeans](#developing-using-netbeans)

---

## Developing using Eclipse ##

Initialize Eclipse IDE, (optional not mandatory) use the [latest](http://www.eclipse.org/downloads/) version of Eclipse IDE for Java EE Developers version Neon or Oxygen either.

1. Open up the WorkSpace of your Project, else create new WorkSpace.
2. Make sure you have Maven plugin installed in your Eclipse IDE.

Maven Eclipse plugin installation step by step:

Open Eclipse IDE
* Click **Help** -> **Install New Software...**
* Click **Add** button at top right corner
* At pop up: fill up Name as "**M2Eclipse**" and Location as "http://download.eclipse.org/technology/m2e/releases" or http://download.eclipse.org/technology/m2e/milestones/1.0
* Tick for the Checkbox "**Maven Integration for Eclipse**" -> Click **Next**
* Select **m2e - Maven Integration for Eclipse** -> Click **Next**
* Select I accept the terms of the license agreement -> **Finish**

Another way to install Maven plug-in for Eclipse:

Open Eclipse IDE

* Click **Help** -> **Eclipse Marketplace.**
* Search for **Maven**.
* Click **Install** button at "**Maven Integration for Eclipse**" m2e section.
* Follow the instruction step by step.

After that installation, **restart** * your Eclipse for the changes to take effect.

After successful installation do the followings in Eclipse:
Go to **Window** --> **Preferences**
Observe, Maven is enlisted at left panel
Finally,

## Developing using IntelliJ IDEA ##

## Developing using Netbeans ##
