# DAC Network Documentation
### I. Data Preparation
#### 1. Website crawling
Package: We use "BeautifulSoup" to retrieve paper information from the ASME website. (for more information, please refer to their official [website](https://www.crummy.com/software/BeautifulSoup/))    
    
URL: The format of ASME website URL to crawl is as follows:
```
http://proceedings.asmedigitalcollection.asme.org/volume.aspx?volumeid=[VOLUME ID PUT HERE]
```
We get papers from 2002 to 2015 using the following volume ids. It worth noting that 2013, 2014, 2015 have two volume ids
```python
vids = [17475,17476,16852,16853,16317,16318,16076,15225,15248,15274,15120,15518,15312,15353,15437,15584,15002]
```
#### 2. Object 
##### Author object
Each author has four attributes: name, author id, nicknames and paper ids.
```python
class Author():
    def __init__(self, name, aid):
        self.name = name
        self.aid = aid
        self.nicknames = []
        self.paper_ids = []
```
##### Paper object
Each paper has the following attributes: title, abstract, year, author name list, paper id, DETC id, URL, author id list, citation list and cited-by list.     
```python
class Paper():
    def __init__(self, title, abstract, year, author_names, pid, detc, url):
        
        self.title = title
        self.abstract = abstract
        self.year = year
        self.author_names = author_names
        self.pid = pid
        self.detc = detc
        self.url = url

        self.author_ids = []
        self.citations = []
        self.cited_by = []
```
#### 3. Identification assignment
To make each author and paper unique, we assign IDs to them. Author IDs are assigned randomly. Paper IDs is assigned by doi. For example: 
```
Title: Multi-Objective Robust Optimization Using Differential Evolution and Sequential Quadratic Programming
ID: doi:10.1115/DETC2013-12293.
```

#### 4. Name disambiguation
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

#### 5. Merging

The program will read from "data/disambiguation.txt" and merge these author objects. For each merging, the following must be carried out:     
(1) add second object' name to first object's nickname list    
(2) for each paper in second object's paper list, change the author id into first object's author id    

#### 6. Mapping
* From author to paper    
Each paper has an author id list and each id corresponds to an author.     
* From paper to author    
Each author has a paper id list and each id corresponds to a paper.     

### II. Network Analysis
#### 1. NetworkX
#### 2. RAKE