# ETL and ELT Overview

## What is ETL?

**ETL (Extract, Transform, Load)** is a traditional data integration process involving:

1. **Extract**: Retrieving data from various sources.  
2. **Transform**: Cleaning and converting data into a suitable format.  
3. **Load**: Storing the transformed data into a target system, such as a data warehouse.

This approach is effective for handling structured data and is widely used in data warehousing.

## What is ELT?

**ELT (Extract, Load, Transform)** reverses the transformation and loading steps:

1. **Extract**: Retrieving data from various sources.  
2. **Load**: Storing raw data directly into the target system.  
3. **Transform**: Processing and transforming data within the target system itself.

ELT leverages the processing power of modern data platforms, allowing for more scalable and efficient data transformations.

## PurpleCube's Approach

PurpleCube is designed with a focus on **ELT**, utilizing in-database processing to maximize performance and scalability.  
This approach reduces data movement and takes full advantage of the processing capabilities of the target system.

---

_For more detailed information, visit the official PurpleCube documentation:_  
[https://support.purplecube.ai/docs/purplecube/latest/overview/etl-and-elt](https://support.purplecube.ai/docs/purplecube/latest/overview/etl-and-elt)
