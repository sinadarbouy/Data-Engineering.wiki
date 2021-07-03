Welcome to the Data-Engineering wiki!
### simple terms:
* **Data Engineering** converts raw data into usable data. 
* **Data Analytics** uses this data to generate insights. 
* **Data Scientists** use Data Analytics and Data Engineering to predict the future using data from the past. 
* **Business Analysts and Business Intelligence Analysts** use these insights and predictions to drive decisions that benefit and grow their business.
### The field of data engineering concerns:
* Collecting source data
* Processing data 
* Storing data
* Making data available to users securely 
### Goal:
The goal of Data Engineering is to make quality data available for analytics and decision-making. And it does this by collecting raw source data, processing data so it becomes usable, storing data, and making quality data available to users securely.  
### The role of a Data Engineer includes:
* Gathering data from disparate sources.
* Integrating data into a unified view for data consumers.
* Preparing data for analytics and reporting.
* Managing data pipelines for a continuous flow of data from source to destination systems.
* Managing the complete infrastructure for the collection, processing, and storage of data.
## Types of Data
* Structured
* Semi-structured
* Unstructured
### Structured:
 Structured data is data that is well organized in formats that can be stored in databases and lend itself to standard data analysis methods and tools; Structured data is objective facts and numbers that can be collected, exported, stored, and organized in typical databases.
* SQL Databases 
* Online Transaction Processing (or OLTP) 
* Spreadsheets 
* Online Forms
* Global Positioning Systems (or GPS) 
* Radio Frequency Identification (or RFID) tags;
* Network and Web server logs
### Semi-structured
Semi-structured data is data that is somewhat organized and relies on meta tags for grouping and hierarchy; 
* E-mails
* XML and other markup languages
* Binary executables 
* TCP/IP packets
* Zipped files 
### Unstructured 
Unstructured data is data that is not conventionally organized in the form of rows and columns in a particular format.
* Web pages
* Social media feeds
* Images in varied file formats (such as JPEG, GIF, and PNG) 
* Video 
* Audio files 
* Documents and PDF files 
* PowerPoint presentations
* Media logs
### languages 
* Querying languages, such as SQL, used for accessing and manipulating data from databases.
* Programming languages such as Python, R, and Java, for developing applications and controlling application behaviour.
* Shell and Scripting languages, such as Unix/Linux Shell, and PowerShell, for automating repetitive operational tasks.
### Data Repository 
*  Databases
*  Data Warehouses
*  Big Data
###  limitations of RDBMS:
* RDBMS does not work well with semi-structured and unstructured data 
* For migration between two RDBMSs, schemas and type of data need to be identical between the source and destination tables.
* Relational databases have a limit on the length of data fields, which means if you try to enter more information into a field than it can accommodate, the information will not be stored
### common types of NoSQL databases
* Key-value store
* Document-based
* Column-based
* graph-based
### Data mining repositories
## Data Warehouses
* **the database servers**, which could be relational, non-relational, or both, that extract data from different sources.
*  **the OLAP Server**, a category of software that allows users to process and analyze information coming from multiple database servers
*  **the client front-end** layer. This tier includes all the tools and applications used for querying, reporting, and analyzing data
## Data Mart
 a sub-section of the data warehouse, built specifically for a particular business function, purpose, or community of users
* provide users' data that is most relevant to them when they need it
* accelerate business processes by providing efficient response times
* provide a cost and time-efficient way in which data-driven decisions can be taken
* improve end-user response time
* and provide secure access and control
## Data lakes
A Data Lake is a data repository that can store large amounts of structured, semi-structured, and unstructured data in their native format. While a data warehouse stores data that has been cleaned, processed and transformed for a specific need, you do not need to define the structure and schema of data before loading it into the data lake. 

***
## ETL(Extract, Transform,Load)
## ELT(Extract, Load,Transform)
## Data Pipeline
### Advantages of ELT
* shortens the cycle between extraction and delivery.
* allows you to ingest volumes of raw data as immediately as the data becomes available.
* ELT affords greater flexibility to analysts and data scientists for exploratory data analytics
* ELT transforms only that data that is required for a particular analysis so it can be leveraged for multiple use cases.
* The entire structure of the data in the warehouse may need to be modified if it is not suited for a new use case
* ELT is more suited to work with Big Data
### Data Pipeline
* encompasses the entire journey of moving data from one system to another, of which ETL and ELT may be subsets
* Data pipelines can be architected for batch processing, streaming data, and a combination of batch and streaming data.
* This is particularly useful for data that needs constant updating, such as data from a sensor monitoring traffic
* supports both long-running batch queries and smaller interactive queries.
* The destination for a data pipeline is typically a data lake,
## Data Integration Usage
* Data consistency across application
* Master data management
* Data sharing between enterprises
* Data migration and consolidation
## Data Integration Include
* includes accessing, queueing, or extracting data from operational systems transforming 
* merging extracted data either logically or physically 
* data quality and governance
* delivering data through an integrated approach for analytics purposes
### The Vs of Big Data
* Velocity (Speed)
* Volume (Scale)
* Variety (Drivers)
* Veracity (Quality of data)
* Value (Profit)
## Big Data Tools
* Hadoop provides distributed storage and processing of large datasets across clusters of computers. One of its main components, the Hadoop File Distribution System, or HDFS, is a storage system for big data.
* Hive is a data warehouse software for reading, writing, and managing large datasets.
* Spark is a general-purpose data processing engine designed to extract and process large volumes of data. 
### Security
## The CIA Triad
* Confidentiality (Controlling unauthorized access)
* Integrity (resource are trustworthy)
* Availability
# security, be it infrastructure, network, application, or data security.
## The architecture of a data
* Data Ingestion or Data Collection Layer, responsible for bringing data from source systems into the data platform.
* Data Storage and Integration Layer, responsible for storing and merging extracted data.
* Data Processing Layer, responsible for validating, transforming, and applying business rules to data.
* Analysis and User Interface Layer, responsible for delivering processed data to data consumers.
* Data Pipeline Layer, responsible for implementing and maintaining a continuously flowing data pipeline.
## Data Wrangling
* Structurally manipulate and combine data using Joins and Unions.
* Normalize data, that is, clean the database of unused and redundant data.
* Denormalize data, that is, combine data from multiple tables into a single table so that it can be queried faster.
## Cleansing activities include
* Profiling data to uncover anomalies and quality issues.
* Visualizing data using statistical methods in order to spot outliers.
* Fixing issues such as missing values, duplicate data, irrelevant data, inconsistent formats, syntax errors, and outliers.
***
Data Governance is a collection of principles, practices, and processes that help maintain the security, privacy, and integrity of data through its lifecycle.
Compliance covers the processes and procedures through which an organization adheres to regulations and conducts its operations in a legal and ethical manner.
## Tools:
* Authentication and Access Control.
* Encryption and Data Masking.
* Hosting options that comply with requirements and restrictions for international data transfers.
* Monitoring and Alerting functionalities.
* Data erasure tools that ensure deleted data cannot be retrieved.

