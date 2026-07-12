Performance tunning is mainly divided into three section.
1. Performance Planning (Mainly deals by Solution Architect)
2. Instance Tunning
3. SQL Tunning


## Instance Tunning
Instance is combination of memory and backgroup process. 

### 1. Memory Allocation 
Inside Instance tuning we have to deal with memory parameter, background process isssues and memory related issues.
- SGA Parameter
- Shared Pool
- Session and process

### 2.  IO Operation 
Operation like bind variable 

### 3. OS Tunning
OS data block 

## What Should we tune
First we should ask what to tune.
1. For High I/0 We can say due to HARD PARSING.
2. Disk Issue (Part of Storage team) - if Disk throught pool is low IO is High. Slow reading and writing of data.
3. High CPU utilization
4. Locking and latching - Locking happens in row and columns (OLPT System). Latch happens on memory

## Issues Related to Performance tuning.

- 1. **Long Running Query** - Problem with query so this require **SQL Tunning**
- 2. **Enough Memory**  - Suppose we has added SGA and PGA during creation. Now Database Capacity Increases it will not handle bundle so need to increase parameter. **Instance Tunning.**
- 3. **Blocking Session** -  Frequently occuring due to poor application design. **Instance + SQL Tunning**
- 4. Poor connection management - Session and Process. Must keep buffer  **Instance tunning**
- 5. Full table Scan - Create index or Rebuild Index. **SQL Tunning.**
- 6. Frequent log Switch - In between (1-5) **Instance + SQL Tunning** 

