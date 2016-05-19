# DAC Network Documentation
### I. Data Preparation
#### 1. Website crawling
Package: We use "BeautifulSoup" to retrieve paper information from the ASME website. (for more information, please refer the website: https://www.crummy.com/software/BeautifulSoup/)    
    
URL: The format of ASME website URL to crawl is as follows:
```
http://proceedings.asmedigitalcollection.asme.org/volume.aspx?volumeid=[VOLUME ID PUT HERE]
```
# DAC Network Documentation
We get papers from 2002 to 2015 using the following volume ids. It worth noting that 2013, 2014, 2015 have two volume ids
```python
vids = [17475,17476,16852,16853,16317,16318,16076,15225,15248,15274,15120,15518,15312,15353,15437,15584,15002]
```
#### 2. Identification assignment
To make each author and paper unique, we assign IDs to them. Author IDs are assigned randomly. Paper IDs is assigned by doi. For example: 
```
Title: Multi-Objective Robust Optimization Using Differential Evolution and Sequential Quadratic Programming
ID: doi:10.1115/DETC2013-12293.
```

#### 3. Name disambiguation
We use the following methods to detect similar names:   

* partial ratio (> 90)    
* Levenshtein distance (<= 2)    
* Levenshtein ratio (> 0.8)    

The distance is a measure of variation while the ratios are measures of agreement. Our program will check each of these measurements and output    
```python
    [id1] [author1] [id2] [author2]
```
for example: 

```python
	3	James Allison	463	James T. Allison
	5	David J. Gorsich	1759	David Gorsich
	8	Q. Cheng	608	Heidi Q. Chen
	10	Steve C. Wang	253	C. Wang
```
then user can manually copy and paste lines that indeed contains names belong to same person into "data/disambiguation.txt"

for example:

```python
	3	James Allison	463	James T. Allison
	5	David J. Gorsich	1759	David Gorsich
```

#### 4. Merging

The program will read from "data/disambiguation.txt" and merge these author objects. For each merging, the following must be carried out:     
(1) add second object' name to first object's nickname list    
(2) for each paper in second object's paper list, change the author id into first object's author id    

#### 5. Mapping
* From author to paper    
Each paper has an author id list and each id corresponds to an author.     
* From paper to author    
Each author has a paper id list and each id corresponds to a paper.     

### II. Network Analysis
#### 1. NetworkX
#### 2. RAKE