## Technological solution and implementation
-----
<p>
The developed solution extracts data from the existing eProcurement systems and converts it to the OCDS standard while allowing the legacy solutions to continue running unaffected. Once the data has been converted to the OCDS it is consolidated in one database. Two reporting modules – one for public authorities and one for the general public – have been set up, which access this data directly through an API. These modules allow users to analyse the eProcurement data and view it through a number of different angles and filters. The overall result is a publicly accessible contract register together with the business intelligence tools to dig into and analyse the contract data.

-----

### Data extraction and transformation

The data drawn upon is extracted in the following ways:
* Directly from the eProcurement system of the National Centre of Marketing
* Data from the eProcurement system of the Belarus Universal Commodity Exchange is sent for publication to the Publication centre for procurement data of the National Centre of Marketing. The data is extracted from the publication centre. 
* Direct extraction from the Belarus Universal Commodity Exchange eProcurement system would have been preferable; however, the project team was not granted direct access to this data.
Middleware is used to extract this data, convert it to the OCDS and store it in a consolidated database. This process is shown in Figure 1. 

_Figure 1: OCDS Transformation and Analytics_

![](https://github.com/DPAteam/Belarus-OCDS-Transformation-and-Analytics/blob/master/Figures/Figure%201%20OCDS%20Transformation%20and%20Analytics_1.png)

The process of developing this data extraction and transformation system has a number of steps. First, there is a systems exploration stage. During this stage, the project team describes the processes by which the eProcurement systems operate, it conducts technical analysis of these business processes and models them using business process modelling notation (BPMN). Following this, an analysis of the system database is conducted in order to understand how it operates, to assess the quality and consistency of the data, and to judge how best to extract the data. Following this, business analysis is conducted in order to map the data in the database onto the OCDS standard. 
Once these analytical phases are complete, the project team develops the APIs through which the data is extracted from the live eProcurement systems and those through which the data is made available for the business intelligence tools also developed.

-----

### Data analytics and transparency tools

The EBRD provides a pre-defined set of dashboards which provide different analytical angles through which the OCDS data can be viewed. These dashboards provide a breakdown between different stages, processes and markets. Aspects such as the number of complaints and challenges, purchases made by a particular public entity, or the number of successful procurement procedures completed can be measured. The data to be examined at different levels of detail, ranging from an overview of the functioning of the procurement system to data on individual public procurers or tenderers.
Drawing on these dashboards, two separate data analytics tools have been provided. The first, “Explorer”, is built for public procurement analysts within the Ministry of Antimonopoly Regulation and Trade as well as other public administrations, and is intended to support their decision-making. The Ministry makes use of Qlik Business Intelligence software in order to view the “Explorer” data. The standard set of dashboards provided by the EBRD was tailored according to the needs of the Ministry and according to the nature and quality of the data available. The Ministry is able to further develop its own aspects to measure and visualise according to their priorities. Using the “Explorer” tool, automated reports on public procurement in Belarus can also be generated. 
The other data analytics tool developed, the “Observer” module, is targeted at the general public – citizens, businesses, and civil society – and is intended to ensure transparency of public procurement spending. The Observer tool is made available online and allows users to view the procurement data according to a number of pre-defined indicators, including aspects such as the percentage of competitive procedures and the breakdown of types of goods being procured. In addition, the online reporting system set up provides measures of public procurement spending over the last week and extracts facts from the systems which are presented as “stories” regarding aspects such as the percent of tenders won by international suppliers, and the focus of public spending in particular regions.

_Figure 2: Data analytics and transparency tools_

![](https://github.com/DPAteam/Belarus-OCDS-Transformation-and-Analytics/blob/master/Figures/Figure%202%20Data%20analytics%20and%20transparency%20tools%202.png)

The EBRD provided support to the Belarus public authorities for the development of the business intelligence tools. This includes not just technical support in relation to the digital tools being used, but support regarding the methodologies to use to calculate the measures of the various procurement procedures. This is done to ensure the proper alignment of the procurement processes followed and the indicators used to measure them.
Following the initial development and delivery of the business intelligence tools, the Ministry had previously unmatched visibility over the eProcurement processes being implemented. On the basis of this it chose to update some of its eProcurement processes. This meant, however, that the business intelligence tools required updating themselves in order to match the revised procedures, delaying the project somewhat.
