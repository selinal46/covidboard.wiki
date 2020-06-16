# Day2 Summary
- Wiki Review
- Day1 Quiz 
- John Hopkins Data
- Change CVS to JSON

## Abbreviations
CVS - comma separated values
JSON - javascript object notation(most common data format on the web)
file.io - file input/output

## Notes
1. use : , colon, at the end of a loop.
2. templist - splits lists.
3. int - turns strings to integers

## Code Breakdown
fileobj = open("test.csv","r") # r,w or a are the options - open file
datalist = fileobj.readlines()                            - read the lines in the file
fileobj.close()                                           - close file
#print(datalist)                

conflist = []                                             - makes an empty list called conflist
for country in datalist:                                  - loops through every line in the file called datalist
    #print(country)                                       
    templist = country.split(",")                         - everytime it loops through, it splits the data from templist
    pname = templist[2]                                   - extract the province name from templist (using index) 
    cname = templist[3]                                   - extract the country name from templist (using index)
    lat = templist[5]                                     - extract the latitude from template (using index
    lon = templist[6]                                     - extract the longitude from templist (using index)
    conf = int(templist[7])                               - extract conf from templist, change from string to integers
                                                            (using index)
    #print(pname + cname + lat + lon + conf)
    conflist.append({"pname":pname,"cname":cname,"lat":lat,"lon":lon,"conf":conf})

#print(conflist)
conflist.sort(key=lambda s: s['conf'], reverse=True)     - sort conflist
fileout = open("test.js","w")                            - writeout file in test.js
fileout.write("data = " + str(conflist))                 - conflist goes into test.js file
fileout.close()                                          close the file



