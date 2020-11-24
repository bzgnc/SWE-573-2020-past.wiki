**1.**	**Introduction**<br><br>
•	**Purpose**<br>
The purpose of this document is to present a description of the SWE-573 project. It will explain the purpose and features of the software, the interfaces of the software, what the software will do and the constraints under which it must operate. This document is intended for users of the software and also potential developers.<br><br>
•	**Product Scope**<br>
SWE-573 Project Software will be a web application that analyzes trends related to a specific topic by fetching, filtering and processing data from social media such as Twitter or Reddit.<br><br>
•	**References**<br>
Software Github:
https://github.com/bzgnc/SWE-573

**2.**	**Intended Audience**

•	Typical Users, such as students, who want to use the application for analyzing trends on social media.<br>
•	Advanced/Professional Users, such as engineers or researchers, who want to use the software for more detailed analysis of a specific topic.<br>
•	Programmers who are interested in working on the project by further developing it or fix existing bugs.<br>


**3.**	**Intended Use**

This product is to be used to analyze the trends and observe the reactions of the people for a specific topic over the social media. For example, a good use case would be analyzing the psychological effects of the interventions of governments, such as lockdowns, masks, against COVID19 on the people.

**4.**	**Overall Description**

Firstly, user will be met with a login screen. After authenticating, the user will reach the application interface. The interface includes a form for keyword selection and a drop down list of available social medias. It also requires the user to enter the date interval for the analysis to be performed. When those are chosen and the application is executed, a topic cloud will appear, visualizing the frequency of the related topics in the comments. And on the other side, a chart showing the frequency of those topics quantitatively will appear. Finally, at the bottom, first 4 comments will be shown and the percentage of the negative/positive comments will be shown on a pie chart and their distribution over the given time interval will be shown on the graph near it. The mockup of the application interface is given below:

![Web Application Mockup](https://github.com/bzgnc/SWE-573/blob/main/Images/Home.png?raw=true)

 

**5.**	**Design Constraints**

The volume of data that can be processed should be limited in order to improve the performance and not to exceed the hardware limitations. Either a sampling among the acquired data should be implemented or the date interval should be limited to a maximum value (i.e. 1 year) .

**6.**	 **System Features**

•	**Functional Requirements**<br><br>
        **1.** Software will be a web application<br>
        **2.** Login and signup pages will be implemented to hold user profiles.<br>
        **3.** Application will use APIs to gather data from various social media.<br>
        **4.** An input field will require a keyword from the user.<br>
	**5.** A date interval input will be required from the user.<br>
        **6.** Topic frequency will be visualized qualitatively with a topic cloud and quantitatively with a bar chart.<br>
        **7.** Positivity/negativity of the comments will be analyzed and visualized with a pie chart. Changes with the time will also be shown with a    graph.<br>
        **8.** First few comments will be shown in a window.<br>


•	**Nonfunctional Requirements**<br><br>
	**1.** Git of GitHub will be used for version management.<br>
	**2.** Wiki of GitHub will be used for documentation.<br>
	**3.** Twitter API or Reddit API will be used for data acquisition<br>
        **4.** Python will be used as the programming language<br>
	**5.** Django will be used as the web framework<br>
	**6.** Postgresql will be used for the relational tables.<br>
	**7.** MongoDB will be used for the unstructured data.<br>
	**8.** Docker will be used for the container structure<br>
	 
