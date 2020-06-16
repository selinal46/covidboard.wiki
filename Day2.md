# Day2 Summary
- Wiki Review
- Day1 Quiz 
- John Hopkins Data
- Change CVS to JSON

## Abbreviations
1. CVS - comma separated values
2. JSON - javascript object notation(most common data format on the web)
3. file.io - file input/output

## Notes
1. use : , colon, at the end of a loop.
2. templist - splits lists.
3. int - turns strings to integers

## Code Breakdown
1. fileobj = open("test.csv","r") # r,w or a are the options   - open file
2. datalist = fileobj.readlines()                              - read the lines in the file
3. fileobj.close()                                             - close file
4. #print(datalist)                
5.
6. conflist = []                                               - makes an empty list called conflist
7. for country in datalist:                                    - loops through every line in the file called datalist
8.     #print(country)                                       
9.     templist = country.split(",")                           - everytime it loops through, it splits the data from 
                                                                 templist
10.    pname = templist[2]                                     - extract the province name from templist (using index) 
11.    cname = templist[3]                                     - extract the country name from templist (using index)
12.    lat = templist[5]                                       - extract the latitude from template (using index
13.    lon = templist[6]                                       - extract the longitude from templist (using index)
14.    conf = int(templist[7])                                 - extract conf from templist, change from string to                                                               
15.                                                              integers (using index)
16.    #print(pname + cname + lat + lon + conf)
17.    conflist.append({"pname":pname,"cname":cname,"lat":lat,"lon":lon,"conf":conf})
18.
19. #print(conflist)
20. conflist.sort(key=lambda s: s['conf'], reverse=True)       - sort conflist
21. fileout = open("test.js","w")                              - writeout file in test.js
22. fileout.write("data = " + str(conflist))                   - conflist goes into test.js file
23. fileout.close()                                            - close the file



