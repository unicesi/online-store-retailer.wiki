# Contents
1. [Requirements](#requirements)
2. [Steps](#steps)
   * Clone the OSR repository
   * Import the repository as a General project
   * Configure the Eclipse project as a Java EE project
   * Compilation of the Vaadin theme and widget set
3. [Troubleshooting](#troubleshooting)

---

## Requirements
Before importing the project in Eclipse, you have to install the following plugins and runtimes:

+ [EGit](http://eclipse.org/egit/)
+ [Apache IvyDE & Vaadin 7](https://vaadin.com/book/vaadin7/-/page/getting-started.eclipse.html)
+ [GlassFish](https://glassfish.java.net/download.html) >= 4

## Steps

[1] Clone the OSR repository
  - Copy the repository URL in the clipboard (Ctrl + c): `https://github.com/unicesi/online-store-retailer`
  - In Eclipse, open the GIT perspective and right-click inside the left panel (Git Repositories), then click in the popup option **Paste Repository Path or URI**. 
  - Fill the text fields in the emergent window (you can skip the port field) and click _Next_.
  - Select the **master** branch and click _Next_.
  - Provide a directory for the repository and click _Finish_.

***

[2] Import the repository as a General project

  - Click in `File > Import`, select **Projects from Git** and click _Next_.

![1. Importing a general project](https://cloud.githubusercontent.com/assets/1284036/5647191/bf2c0168-9651-11e4-92ed-9a74d931630c.png)

  - Select **Existing local repository** as the repository source, and click _Next_.

![2. Importing a general project](https://cloud.githubusercontent.com/assets/1284036/5647189/bf281954-9651-11e4-99c8-942f28e525a0.png)

  - Select the Git repository you created in `step 1`, and click _Next_.

![3. Importing a general project](https://cloud.githubusercontent.com/assets/1284036/5647190/bf29f3f0-9651-11e4-814c-69171185b496.png)

  - Be sure option *Import as general project* is selected and click _Next_.

![4. Importing a general project](https://cloud.githubusercontent.com/assets/1284036/5647192/bf30c130-9651-11e4-88fc-41284fc83620.png)

  - Give your project a name and click _Finish_.

![5. Importing a general project](https://cloud.githubusercontent.com/assets/1284036/5647193/bf33b764-9651-11e4-937e-726bbf9c175d.png)

***

[3] Once you have imported your repository in Eclipse, you have to configure the characteristics and requirements for your Java EE project (the project facets).
  - Right-click in your project, and click in the **Properties** option.

![1. Configuring as Java EE project](https://cloud.githubusercontent.com/assets/1284036/5647264/6ef0946a-9652-11e4-8ac8-ac551328f534.png)

  - In the left panel select **Project Facets** and click **Convert to faceted form** in the main panel.

![2. Configuring as Java EE project](https://cloud.githubusercontent.com/assets/1284036/5647195/bf3d90ae-9651-11e4-8a2c-1fc74e783e5a.png)

  - In the _Project Facets_ panel, select `Java 1.6`, `Vaadin 7.0`, and `Dynamic Web Project 3.0`. Additionally, in the _Runtimes_ panel select `Glassfish 4`. Click in _Ok_.

![3. Configuring as Java EE project](https://cloud.githubusercontent.com/assets/1284036/5647196/bf3f040c-9651-11e4-8596-0af4921532b5.png)

- Open the properties window again (`Right-click > Properties`) and select the option **Java Build Path**. Then, in the right panel, click in **Add Library** and select **IvyDE Managed Dependencies**; click _Next_ and the _Finish_.

![4. Configuring as Java EE project](https://cloud.githubusercontent.com/assets/1284036/5647197/bf419226-9651-11e4-8033-2b37d16ee503.png)

![5. Configuring as Java EE project](https://cloud.githubusercontent.com/assets/1284036/5647198/bf4a84bc-9651-11e4-9ffd-c3e3429d1638.png)

  - In the same window, select **Deployment Assembly** from the left panel. Click in **Add** from the right panel and select **Java Build Path Entries** and click _Next_. Finally, select Ivy and click _Finish_.

***

[4] The final step consists in compiling the Vaadin theme and widget set; as you can see, these files have been excluded from the repository, and it is your responsibility to compile them when needed. To compile those files using the Vaadin 7.0 plugin, click the **Compile** button (two gears) in the toolbar.

![Vaadin compile button](https://cloud.githubusercontent.com/assets/1284036/5648072/a5ca6a40-9659-11e4-95b5-95b282bb1fbb.png)

At this point your Java EE project is ready to be deployed in Glassfish. You should be able to navigate to the store visiting `http://localhost:8080/<your-project-name>` (if you are using port 8080).

## Troubleshooting

If project deployment raises the error "failed to load widgetset.nocache.js" (or similar), you may want to check that the _WebContent/WEB-INF/web.xml_ file points to the correct directory, which can be found under WebContent/VAADIN/widgetsets. The web.xml should look like this:

    <servlet>
        ...
        <init-param>
    	    <description>
    	        Application widgetset
            </description>
    	    <param-name>widgetset</param-name>
    	    <param-value>co.edu.icesi.driso.osr.ui.widgetset.OnlinestoreretaileruiWidgetset</param-value>
        </init-param>
        ...
    </servlet>

The `<param-value>` must be the widgetset directory name, for example `co.edu.icesi.driso.osr.ui.widgetset.«widgetset-given-name»`.