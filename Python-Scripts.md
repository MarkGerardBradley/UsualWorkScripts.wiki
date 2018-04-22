### Log all MXD layer connections from 1st July to present
```
'''
Program
- finds all layers in all mxds if after the 1st July 2016 across the N:drive on all teams' directories.
- outputs a csv file named from the team directory with today's date and time.
- csv will be populated on the fields: Team, MXD_Count, MXD_Path, MXD_DataFrames, Layer_Count, Layers, Date
- outputs a txt log file with today's date and time to log corrupt MXDs.

Use:
Simply run from any directory and the output csv file will be created.  

Requirements:
- use 64-bit python to avoid crashing.

When creating Excels from the resulting CSV files add a field called Types, and SDE.

In field Types use this formula:
=INDEX({".dat",".dbf",".bil",".csv",".gdb",".jpg",".lyr",".shp",".txt",".tif",".tiff",".xls","xlsx",".xml","SDE"}
,MATCH(1,COUNTIF(G2,"*"&{".dat",".dbf",".bil",".csv",".gdb",".jpg",".lyr",".shp",".txt",".tif",".tiff",".xls","xlsx",".xml",""}&"*"),0))

In field SDE use this formula:
=NOT(ISERROR(SEARCH(J2,"SDE")))

'''
import arcpy, os, sys, time, datetime, csv 
from time import strftime

arcpy.gp.overwriteOutput = True
root = r"Z:"

mylist = []                                                                       
today = datetime.date.today()
mylist.append(today)
clock = strftime('%H-%M-%S')
date_time = str(today) + str('_'+ clock)
cwd = os.getcwd()

                                                 
startTime = datetime.datetime.now()  
print "Start script: " + startTime.strftime("%Y-%m-%d %H:%M:%S")



teams = ['AWD','Biodiversity', 'General', 'Heritage', 'Industry', 'Marine', 'NRM', 'NRS', 'Parks', 'PerfQAnalyzer',
         'Remote_Sensing', 'Sample_project', 'Science_Partnerships', 'Share', 'SoE', 'Spatial_Systems', 'Species',
         'Veg', 'Water', 'Web_GIS']

for team in teams:

    print teams

    csv_file = str(cwd) + "\\" + team + "_" + date_time + ".csv"
    txt_file = str(cwd) + "\\" + team + "_" + date_time + ".txt"

    with open(csv_file, 'wb') as outfile:
        writer = csv.DictWriter(outfile, fieldnames = ["Team", "Date", "MXD_Count", "MXD_Path", "MXD_DataFrames", "Layer_Count", "Dataset_Source", "Connection_Type", "Layers"], delimiter = ',')
        writer.writeheader()
    outfile.close()

    csv_file = str(cwd) + "\\" + team + "_" + date_time + ".csv"

    directory = root + "\\" + team
   
    for path, subdirs, files in os.walk(directory):
          countA=0
          for filename in files:
              f = os.path.join(path, filename)

              if f.lower().endswith(".mxd"):
                  if os.path.exists(f): 
                      a = os.stat(f)
                      c = a.st_ctime
                      now = time.time()
                      cutoff = 1467331200 # 1419984000 1st July 2016 https://www.epochconverter.com/

                      if c > cutoff:
                          date = datetime.datetime.fromtimestamp(c).strftime('%Y-%m-%d')
                          
                          if os.path.exists(f):
                              countA+=1
                              mxd = arcpy.mapping.MapDocument(f)

                          try:
                                DFList = arcpy.mapping.ListDataFrames(mxd)
                                
                                countB=0
                                for df in DFList:
                                    countB+=1
                                    if df.description == "": descValue = "None"
                                    else: descValue = df.description

                                    lyrList = arcpy.mapping.ListLayers(mxd, "", df)
                                    countC=0

                                    for lyr in lyrList:
                                        if lyr.supports("dataSource"):
                                        
                                              countC+=1
                                              connection_type = os.path.basename(lyr.dataSource)
                                              line = team + "," + date + "," + str(countA) + "," +  f + "," + str(countB) + "," + str(countC) + "," + lyr.dataSource + "," + connection_type + "," + lyr.name
                                              line = line.encode('ascii', 'ignore').decode('ascii')

                                              with open(csv_file, 'a') as outfile:
                                                  outfile.write(str(line))
                                                  outfile.write('\n')
                                              outfile.close()
                                        else:
                                             continue      
                          except:
                              Exception
                              continue
                                      
                  else:
                      with open(txt_file, 'a') as outfile:
                          outfile.write(str(f))
                          outfile.write('\n')
                          outfile.close()                         
                          print f, ' error'
                      continue
                    
currentTime = datetime.datetime.now()  
elapsedTime = currentTime - startTime
print ' '
print currentTime.strftime("%Y-%m-%d %H:%M:%S")  
print 'Total Time Elapsed: ' + str(elapsedTime)
print ' '
            
```
### Log corrupt geodatabases, 9.3 and 10.x geodatabases, and compress/compact 10.x geodatabases
```
'''
Program purpose
- to enable a data management and audit of geodatabases on a mapped drive.

Program use
- script can be run from any directory provided path directory is given.

Note the program will in order:
- only target geodatabases before 1st January 2015
- will skip over 9.3 version geodatabases
- log the 9.3 geodatabases
- compress/compact 10.x geodatabases
- log compressed/compacted geodatabases
- skip corrupt geodatabases
- log corrupt geodatabases
- script shell gives a start and finish time

Requirements
- comtypes
'''

import arcpy, os, sys, time, datetime, logging 
from time import strftime
sys.path.append(r"C:\Python27\ArcGIS10.2\Lib\site-packages\comtypes")
import OBL_Setup, Snippets
import comtypes
import comtypes.gen.esriSystem as esriSystem
import comtypes.gen.esriGeoDatabase as esriGeoDatabase
import comtypes.gen.esriDataSourcesGDB as esriDataSourcesGDB
import comtypes.gen.esriDataSourcesFile as esriDataSourcesFile
import comtypes.gen.esriDataSourcesRaster as esriDataSourcesRaster
Snippets.GetStandaloneModules()
Snippets.InitStandalone()
from OBL_Setup import GetESRIModule, CType, NewObj # https://gis.stackexchange.com/a/5082/753

path = "C:" # path directory 
##cwd = os.getcwd()
##path = cwd
clean_path = str(path).replace(':','').replace("\\","")

mylist = []                                                                       
today = datetime.date.today()
mylist.append(today)
clock = strftime('%H-%M-%S')
date_time = str(today) + str('_'+ clock)

GDB_93       =   clean_path + "_GDB_9.3_" + date_time + ".txt"
compress_log =   clean_path + "_Compress_Log_" + date_time + ".txt"
corrupt_log  =   clean_path + "_Corrupt_Log_" + date_time + ".txt"
log          =   clean_path + "_Process_Log_" + date_time + ".txt"
##logging.basicConfig(filename = log, level = logging.DEBUG)

print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
print

countA=0
countB=0
countC=0

for dirname, dirnames, filenames in os.walk(path):
    if dirname.endswith(".gdb"):

        desc = arcpy.Describe(dirname)
        gdb = dirname
        base = os.path.basename(gdb)
        a = os.stat(gdb)
        c = a.st_ctime
        now = time.time()               
        cutoff = 1419984000 # 1419984000 31st Dec 2014 https://www.epochconverter.com/

        if c < cutoff: # cutoff age of gdb less than 31st Dec 2014

            def GetGDBReleaseVersion(gdbPath): # comtypes to find version of geodatabase
                """Gets the release version of the given geodatabase."""
                esriGeoDatabase = GetESRIModule("esriGeoDatabase")
                esriGeoprocessing = GetESRIModule("esriGeoprocessing")
                gpUtilities = NewObj(esriGeoprocessing.GPUtilities, esriGeoprocessing.IGPUtilities)
                try:
                    dataset = gpUtilities.OpenDatasetFromLocation(gdbPath)
                    workspace = CType(dataset, esriGeoDatabase.IWorkspace)
                    gdbRelease = CType(workspace, esriGeoDatabase.IGeodatabaseRelease2)
                    return "%d.%d" % (gdbRelease.MajorVersion + 7, gdbRelease.MinorVersion)
                except:
                    return None

            if __name__ == "__main__":
                version =  GetGDBReleaseVersion(dirname)

                try: 
                    if version == str(9.3): # finds 9.3 version geodatabases and logs them
                        countA+=1
                        info = countA, gdb, base, time.ctime(a.st_ctime), time.ctime(a.st_ctime), str(version) # [directory, gdb, most_recent_access,created]
                        clean_info1 = str(info).replace('(','').replace(')','').replace("'","")
                        print clean_info1
                        with open(GDB_93, 'a') as f:
                            f.write(str(clean_info1) + os.linesep)
                            f.close()                           

                    elif version == str(10.0): # finds 10.x version geodatabases, compresses and compacts them and logs them                
                        countB+=1
                        info = countB, gdb, base, time.ctime(a.st_ctime), time.ctime(a.st_ctime), str(version) # [directory, gdb, most_recent_access,created]
                        clean_info2 = str(info).replace('(','').replace(')','').replace("'","")
                        print clean_info2
                        with open(compress_log, 'a') as f:
                            f.write(str(clean_info2) + os.linesep)
                            f.close()
                        lossless = "Lossless compression"
                        arcpy.CompressFileGeodatabaseData_management(dirname, lossless)
                        arcpy.Compact_management(dirname)


                    elif hasattr(desc, "workspaceFactoryProgID") and \
                         desc.workspaceFactoryProgID != "esriDataSourcesGDB.FileGDBWorkspaceFactory.1": # finds corrupt geodatabases and logs them
                        countC+=1
                        info = countC, gdb, base, time.ctime(a.st_ctime), time.ctime(a.st_ctime), "corrupt" # [directory, gdb, most_recent_access,created]
                        clean_info3 = str(info).replace('(','').replace(')','').replace("'","")
                        print clean_info3
                        with open(corrupt_log, 'a') as f:
                            f.write(str(clean_info3) + os.linesep)
                            f.close()
                        pass
                          
                except:
                    Exception                    
   
print          
print 'Process ended: ', strftime('%a, %d %b %Y %H:%M:%S')                  

``` 
### Feature Class summary
``` 
'''
Tool Purpose:
To collate to a single Excel the details on one or more geodatabases containing feature classes with the following information.

1.	Number of geodatabases read from target directory
2.	Number of feature classes read
3.	The directory read
4.	Name of the feature classes
5.	Feature class type
6.	Shape type
7.	Whether the feature class has a spatial index (TRUE or FALSE)
8.	Row count
9.	The megabyte size
10.	The date of issue (modification date)
11.	The time of issue (modification time)
12.	The Date of Audit (which is optional from the user).

Requirements:
- comtypes to wrap the ESRI ArcGIS Visual Basic 6 Objects in Python
- win32com to wrap Excel macro in Python.

'''


import arcpy, os, sys, time, shutil, datetime
from time import strftime
sys.path.append(r"C:\Python27\ArcGIS10.2\Lib\site-packages\comtypes")
import OBL_Setup, Snippets
import comtypes
import comtypes.gen.esriSystem as esriSystem
import comtypes.gen.esriGeoDatabase as esriGeoDatabase
import comtypes.gen.esriDataSourcesGDB as esriDataSourcesGDB
import comtypes.gen.esriDataSourcesFile as esriDataSourcesFile
import comtypes.gen.esriDataSourcesRaster as esriDataSourcesRaster
Snippets.GetStandaloneModules()
Snippets.InitStandalone()
import os.path
from win32com.client import Dispatch

try:

    workspace = arcpy.GetParameterAsText(0)
    Date_Audit = arcpy.GetParameterAsText(1)
    output = arcpy.GetParameterAsText(2)


    mylist = []                                                                       
    today = datetime.date.today()
    mylist.append(today)
    clock = strftime('%H-%M-%S')
    date_time = str(today) + str('_'+ clock)


    saved = output + "\\" + "Excel_FeatureClass_Summary_" + str(date_time) + ".xlsx" 

    def summary():
       
        xlApp = Dispatch("Excel.Application")
        xlApp.Visible = 1              
        wb = xlApp.Workbooks.Add() 

        arcpy.AddWarning("Summary Excel created, wait...")      

        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 1).Value = "Directory_Number"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 2).Value = "File_Number"
        xlApp.ActiveSheet.Cells(1, 3).Value = "Directory"
        xlApp.ActiveSheet.Cells(1, 4).Value = "Feature_Class"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 5).Value = "Feature_Type"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 6).Value = "Shape_Type"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 7).Value = "Spatial_Index"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 8).Value = "Row_Count"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 9).Value = "Megabytes"
        xlApp.ActiveSheet.Cells(1, 10).Value = "Date_Issue"
        xlApp.ActiveSheet.Cells(1, 11).Value = "Time_Issue"
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(1, 12).Value = "Date_Audit"

        col=1
        row=0
        dir_row=0
       
        dirpath_sort = []
        for dirpath, dirnames, files in arcpy.da.Walk(workspace,datatype=['FeatureClass']): 
            
            dirpath_sort.sort(dirpath)
            if ".gdb" in dirpath:
                arcpy.env.workspace = dirpath
                dir_row+=1

                arcpy.AddMessage("Processing: " + (dirpath))

                f_sort = []
                for f in files:
                    row+=1
                    f_sort.sort(f)
                    
                    path =  os.path.join(dirpath, f) 
                    desc = arcpy.Describe(path)
                    featureType = desc.featureType
                    shapeType = desc.shapeType
                    hasSpatialIndex = desc.hasSpatialIndex
                                            
                    rows = arcpy.GetCount_management(path)
                    rows_count = int(rows.getOutput(0))      
                                       
                    pWSF = Snippets.NewObj(esriDataSourcesGDB.FileGDBWorkspaceFactory, \
                    esriGeoDatabase.IWorkspaceFactory)
                    pWS = Snippets.CType(pWSF.OpenFromFile(os.path.abspath(dirpath),0), esriGeoDatabase.IFeatureWorkspace)
                    pDS = Snippets.CType(pWS.OpenFeatureClass(f), esriGeoDatabase.IDataset)

                    FCSize(pWS,pDS)
                    FC_Size = FCSize(pWS,pDS)
                    FCsize = format(FC_Size, ',.2f')
                    FCModified(pWS,pDS)
                    FCMod = FCModified(pWS,pDS)

                    FCsize = str(FCsize)
                    FCMod = str(FCMod)
                    Date_Issue = FCMod[:-9]
                    Time_Issue = FCMod[-8:]
                    

                    feature_classes = str(dir_row)+ '|' + str(row) + '|' +dirpath+ '|' +f+ '|' +featureType+ '|' +shapeType+ '|' +str(hasSpatialIndex)+ '|' +str(rows_count)+ '|' +FCsize + '|' + str(Date_Issue)+ '|' + str(Time_Issue) + '|'+ str(Date_Audit) 
                                                        
                    xlApp.ActiveSheet.Columns.AutoFit()
                    xlApp.ActiveSheet.Cells(row+1, col).Value = feature_classes
                    xlApp.ActiveSheet.Cells(row+1, col+0).Value = feature_classes.split('|')[0]
                    xlApp.ActiveSheet.Cells(row+1, col+1).Value = feature_classes.split('|')[1]
                    xlApp.ActiveSheet.Cells(row+1, col+2).Value = feature_classes.split('|')[2]
                    xlApp.ActiveSheet.Cells(row+1, col+3).Value = feature_classes.split('|')[3]
                    xlApp.ActiveSheet.Cells(row+1, col+4).Value = feature_classes.split('|')[4]
                    xlApp.ActiveSheet.Cells(row+1, col+5).Value = feature_classes.split('|')[5]
                    xlApp.ActiveSheet.Cells(row+1, col+6).Value = feature_classes.split('|')[6]
                    xlApp.ActiveSheet.Cells(row+1, col+7).Value = feature_classes.split('|')[7]
                    xlApp.ActiveSheet.Cells(row+1, col+8).Value = feature_classes.split('|')[8]
                    xlApp.ActiveSheet.Cells(row+1, col+9).Value = feature_classes.split('|')[9]
                    xlApp.ActiveSheet.Cells(row+1, col+10).Value = feature_classes.split('|')[10]
                    xlApp.ActiveSheet.Cells(row+1, col+11).Value = feature_classes.split('|')[11]

                                                                           
        wb.SaveAs(saved) 
        arcpy.AddWarning("Summary Excel saved to: " + (saved))

                    

    def FCModified(dirpath,f):
        pTab = dirpath.OpenTable(f.Name)
        pDFS = Snippets.CType(pTab,esriGeoDatabase.IDatasetFileStat)
        return datetime.datetime.fromtimestamp(pDFS.StatTime(2)).strftime('%Y-%m-%d %H:%M:%S') 
                                      
                
    def FCSize(dirpath,f):
        pTab = dirpath.OpenTable(f.Name)
        pDFS = Snippets.CType(pTab,esriGeoDatabase.IDatasetFileStat)
        return convert_bytes(pDFS.StatSize)

    def convert_bytes(bytes):
        bytes = float(bytes)  
        size = bytes/1048576
        return size

    summary()
       
except:
    arcpy.AddWarning("If you want to rerun this tool close the Excel.")

```    

### Example: routine loop
```
'''
Purpose:
Example of a routine loop for windows scheduler.
This loop concept can be used where automated tasks are required on a routine period.

'''
import os, sys, time, glob, datetime, shutil, sched
from subprocess import call
from time import strftime

s = sched.scheduler(time.time, time.sleep)
cwd = os.getcwd()

def delete_cycle(sc): 
    print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')

    mylist = []                                                                       
    today = datetime.date.today()
    mylist.append(today)
    clock = strftime('%H-%M-%S')
    date_time = str(today) + str('_'+ clock)
    LOG = cwd + "\\" + "log_" + date_time + ".txt"

    text = open(LOG, 'w')
    for i in range(1,10001):
        text.write(str(i) + os.linesep)   

    for logs in glob.glob("*log*.txt"):
        print logs

        t = os.stat(logs)
        c = t.st_ctime
        now = time.time()
        print now, "now time"
        cutoff = now - (30) ##cutoff = now - (7 * 86400) # 1 week in seconds
        print cutoff, "cutoff time"
      
        if c < cutoff:   
            full_path_log = os.path.join(cwd, logs)
            os.remove(cwd + "\\" + logs)
            print full_path_log, 'deleted'

    s.enter(5, 1, delete_cycle, (sc,))    
    print 'Process ended: ', strftime('%a, %d %b %Y %H:%M:%S')        
s.enter(5, 1, delete_cycle, (s,))
s.run()

```

### Collate Indexes and Privileges

```

'''
Purpose:
- produces in CSV output the privileges and indexes across all 5 instances of the entire Oracle database.
- Can enable further monitoring of privileges and indexes which are created constantly.

Note:
- CSV files are named after today's date and time.
- Any CSV file over 7 days of age is deleted to save mapped drive space.

'''
import arcpy, string, os, sys, time, glob, datetime, shutil
from time import strftime
from shutil import copyfile
from arcpy import env

    
class log_maker: 
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()    
writer = log_maker(sys.stdout, 'Indexes_&_Privileges_LOG.txt') 
sys.stdout = writer

print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')

cwd = os.getcwd()

SDEs = ["SDE_SPATTEST.sde", "SDE_SPATPROD.sde", "SDE_SPATDEV.sde","SDE_GISPUBPR.sde","SDE_GISPROD.sde"]
 
for SDE in SDEs:

    mylist = []                                                                       
    today = datetime.date.today()
    mylist.append(today)
    clock = strftime('%H-%M-%S')
    date_time = str(today) + str('_'+ clock)
    name = os.path.basename(SDE)
    
    def indexes():         
        folder = "INDEX"
        location = cwd + "\\" + folder      
        if not os.path.exists(location):                        
            os.makedirs(location)
            indexes_file = str(cwd) + "\\" + folder + "\\" + str(name) + "_" + "Indexes" + "_" + date_time + ".csv"
            
        if os.path.exists(location):  
            indexes_file = str(cwd) + "\\" + folder + "\\" + str(name) + "_" + "Indexes" + "_" + date_time + ".csv"                    

            workspace = "Database Connections" + "\\" + SDE                               
            arcpy.env.workspace = workspace
            try:                            
    
                SQL = """
                SELECT OWNER, TABLE_NAME, INDEX_NAME, UNIQUENESS
                FROM ALL_INDEXES
                ORDER BY OWNER, TABLE_NAME, INDEX_NAME      
                """
                sqlConn = arcpy.ArcSDESQLExecute(workspace)
                result = sqlConn.execute(SQL)                        

                file = open(indexes_file, 'w')
                for row in result:
                    arcpy.AddMessage(row)
                    line = ""
                    for i in row:
                        line += str(i) + ","
                    file.write(line + "\n")
                file.close()
                del result
                print "SUCCESS - index: ", workspace 
                
            except Exception:
                print "FAILED - index: ", workspace 
                pass                    
    indexes()

    def privileges():
        folder = "PRIVILEGE"                                                          
        location = cwd + "\\" + folder
        if not os.path.exists(location):                        
            os.makedirs(location)
            privileges_file = str(cwd) + "\\" + folder + "\\" + str(name) + "_" + "Privileges" + "_" + date_time + ".csv"             

        if os.path.exists(location):  
            privileges_file = str(cwd) + "\\" + folder + "\\" + str(name) + "_" + "Privileges" + "_" + date_time + ".csv"

            workspace = "Database Connections" + "\\" + SDE            
            arcpy.env.workspace = workspace
        try:  

            SQL = """ 
            SELECT * FROM DBA_TAB_PRIVS
            """    
            sqlConn = arcpy.ArcSDESQLExecute(workspace)
            result = sqlConn.execute(SQL)            
            file = open(privileges_file, 'w')
            for row in result:
                arcpy.AddMessage(row)
                line = ""
                for i in row:
                    line += str(i) + ","
                file.write(line + "\n")
            file.close()
            del result
            print "SUCCESS - privilege: ", workspace

        except Exception:
            print "FAILED - privilege: ", workspace 
            pass                  
    privileges()

def merge_folder():    
    dest = cwd + "\\" + "MERGE"
    index = cwd + "\\" + "INDEX"
    privilege = cwd + "\\" + "PRIVILEGE"

    if not os.path.exists(dest):                        
        os.makedirs(dest)
        print dest, "folder created"  

    if os.path.exists(dest):
        print dest, "folder exists" 

    for files in os.listdir(index):
        if files.endswith(".csv"):
            items = index + "\\" + files        
            shutil.copy(items, dest)
            print files, "copied to", dest
            
    for files in os.listdir(privilege):
        if files.endswith(".csv"):
            items = privilege + "\\" + files        
            shutil.copy(items, dest)
            print files, "copied to", dest
merge_folder()


import csv, os, sys, glob, time, datetime
from time import strftime

def add_filename():
    dest = cwd + "\\" + "MERGE"
    for filenames in os.listdir(dest):
        if filenames.endswith(".csv"):
            print "Processing: ", filenames
            data = []
            filepaths = dest + "\\" + filenames    
            with open(filepaths) as finput:
                for i, row in enumerate(csv.reader(finput)):
                    to_append = filenames[:-24] # to_append = "Filename" if i == 0 else filename
                    data.append(row+[to_append])
                out = dest + "\\" + filenames    
                with open(out,'wb') as foutput:
                    writer = csv.writer(foutput)
                    for row in data:
                        writer.writerow(row)

print "File names added to CSV's"
add_filename()


def add_header_and_merge_csv():

    mylist = []                                                                       
    today = datetime.date.today()
    mylist.append(today)
    clock = strftime('%H-%M-%S')
    date_time = str(today) + str('_'+ clock)

    Privileges_CSV_File = cwd + "\\" + 'Privileges_Merge' + '_' + date_time + '.csv'
    Indexes_CSV_File = cwd + "\\" + 'Index_Merge' + '_' + date_time + '.csv'

    dest = cwd + "\\" + "MERGE"


    with open(Privileges_CSV_File, 'wb') as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames = ["GRANTEE", "OWNER", "TABLE_NAME", "GRANTOR", "PRIVILEGE", "GRANTABLE", "HIERARCHY", "BLANK", "SDE"], delimiter = ',')
        writer.writeheader()
    print "GRANTEE OWNER TABLE_NAME GRANTOR PRIVILEGE GRANTABLE HIERARCHY BLANK SDE header add to: ", Privileges_CSV_File

    with open(Indexes_CSV_File, 'wb') as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames = ["OWNER", "TABLE_NAME", "INDEX_NAME", "UNIQUENESS", "BLANK", "SDE"], delimiter = ',')
        writer.writeheader()
    print "OWNER TABLE_NAME INDEX_NAME UNIQUENESS BLANK SDE header added to: ", Indexes_CSV_File

        
    priv_files = glob.glob(dest + "\\" + "*ileges*.csv") # merges privileges csv's only 
    print priv_files
    with open(Privileges_CSV_File,'a') as fout:
        
        for filename in priv_files:
            print filename 
            with open(filename) as fin:
                for line in fin:
                    fout.write(line)

    index_files = glob.glob(dest + "\\" + "*ndexes*.csv") # merges indexes csv's only 
    print index_files
    with open(Indexes_CSV_File,'a') as fout:
        
        for filename in index_files:
            print filename 
            with open(filename) as fin:
                for line in fin:
                    fout.write(line)      

add_header_and_merge_csv()


def delete_folders():

    index = "INDEX"
    index = cwd + "\\" + index 
    if os.path.exists(index):
        shutil.rmtree(index)
        print index, 'folder deleted'

    privilege = "PRIVILEGE"
    privilege = cwd + "\\" + privilege 
    if os.path.exists(privilege):
        shutil.rmtree(privilege)
        print privilege, 'folder deleted'

    merge = "MERGE"
    merge = cwd + "\\" + merge 
    if os.path.exists(merge):
        shutil.rmtree(merge)
        print merge, 'folder deleted'

delete_folders()

        
print 'Process ended: ', strftime('%a, %d %b %Y %H:%M:%S')

```

### Compare feature class schema

```
'''
Purpose:
- This ArcGIS tool compares  the schema of two feature classes.

Output:
- produces an Excel file showing the sameness or differences betweem two schema. 
- Sameness rows will be green and differences in orange.
- A row count is also given and if same the row will be blue and if different the row will be red.
- Excel file will be named with today's date and time.

Requirements:
win32com.client : https://sourceforge.net/projects/pywin32/files/pywin32/Build%20220/

'''

import arcpy, datetime, os, time
from time import strftime
from arcpy import env
import os.path
from win32com.client import Dispatch

arcpy.env.overwriteOutput = True

datasetone =  arcpy.GetParameterAsText(0)
datasettwo = arcpy.GetParameterAsText(1)
excel_file_directory = arcpy.GetParameterAsText(2)
##write_over = arcpy.GetParameterAsText(3)

# Excel_Directory_to_save_to = parameter(02)

mylist = [] # creates today's date for the Excel saved file name.
today = datetime.date.today()
mylist.append(today)
time = strftime('%H-%M-%S')
date_time = str(today) + str('_'+ time)

try:
    xlApp = Dispatch("Excel.Application")
    xlApp.Visible = 1
    wb = xlApp.Workbooks.Add() # all to be added to wb
             
    result2 = arcpy.GetCount_management(datasetone)
    count2 = int(result2.getOutput(0))
    result3 = arcpy.GetCount_management(datasettwo)
    count3 = int(result3.getOutput(0))    
    QA_count = count2 - count3 # calculates if there is a difference in record counts on datasets

    xlApp = Dispatch("Excel.Application")
    xlApp.Visible = 1

    row=1 #Create Excel Headings
    col=1 

    datasets = [x for x in [datasetone, datasettwo] if x != '']# creates a list of all dataset locations for each dataset
    arcpy.AddWarning("Datasets to input for schema comparison...")
    arcpy.AddMessage(datasets)

               
    name1 = os.path.basename(datasetone) # gets the file name from the path
    name2 = os.path.basename(datasettwo)

    master_dataset = [f.name for f in arcpy.ListFields(datasetone)] # prints fields of datasetone
    arcpy.AddWarning("Master feature class: " + (name1))
    arcpy.AddMessage(master_dataset)


    second_dataset = [f.name for f in arcpy.ListFields(datasettwo)] # prints fields of datasettwo
    arcpy.AddWarning("Second feature class: " + (name2))
    arcpy.AddMessage(second_dataset)

    master_fields = []
    for ds in datasets:
        for field in arcpy.ListFields(ds):
            f  = field.name+'|'+field.type+'('+ str(field.length)+')'
            if f not in master_fields:
                master_fields.append(f)          
    master_fields.sort()
    col=1
    row=1

    # prints field details from input datasets to excel.
    # for colours in Excel see: https://msdn.microsoft.com/en-us/library/cc296089(v=office.12).aspx
    for dataset in datasets:
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(row, col).Value = os.path.basename(dataset)
        #create headings for datsetone columns
        xlApp.ActiveSheet.Cells(row, col).interior.colorindex = 24          # 24 is a light grey blue
        xlApp.ActiveSheet.Cells(row, col+1).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row+1, col).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row+1, col+1).interior.colorindex = 24    
        xlApp.ActiveSheet.Cells(row+1, col).Value = 'Field Name'
        #create headings for datasettwo columns
        xlApp.ActiveSheet.Cells(row, col).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row, col+1).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row+1, col).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row+1, col+1).interior.colorindex = 24
        xlApp.ActiveSheet.Columns.AutoFit()
        xlApp.ActiveSheet.Cells(row, col).Value = os.path.basename(dataset)    
        xlApp.ActiveSheet.Cells(row+1, col+1).Value = 'Field Length'

        row = 3
        ds_fields = [field.name+'|'+field.type +'('+ str(field.length)+')'for field in arcpy.ListFields(dataset)] #creates list based on field names and properties for each dataset
        
        for master_field in master_fields:
            if master_field in ds_fields: 
                xlApp.ActiveSheet.Cells(row, col).interior.colorindex = 43      # 43 is a light green
                xlApp.ActiveSheet.Cells(row, col).Value = master_field.split('|')[0]
                xlApp.ActiveSheet.Cells(row, col+1).interior.colorindex = 43
                xlApp.ActiveSheet.Cells(row, col+1).Value = master_field.split('|')[1]
                
            else:
                xlApp.ActiveSheet.Cells(row, col).interior.colorindex = 46      # 46 is orange
                xlApp.ActiveSheet.Cells(row, col+1).interior.colorindex = 46
                xlApp.ActiveSheet.Cells(row, col).Value = 'N/A'
               
            row+=1
            xlApp.ActiveSheet.Cells(row, col).Value = 'count'
        
        result = arcpy.GetCount_management(dataset)
        count = int(result.getOutput(0))

        xlApp.ActiveSheet.Cells(row, col).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row, col+1).interior.colorindex = 24
        xlApp.ActiveSheet.Cells(row, col+1).Value = count

    # QA section    
        if QA_count == 0:
            xlApp.ActiveSheet.Columns.AutoFit()

            xlApp.ActiveSheet.Cells(row+1, col+1).interior.colorindex = 4   # 4 is bright green
            xlApp.ActiveSheet.Cells(row+1, col+1).Font.Bold = True          # makes text bold
            xlApp.ActiveSheet.Cells(row+1, col).Font.Bold = True
            xlApp.ActiveSheet.Cells(row+1, col+1).Value = count2
            xlApp.ActiveSheet.Cells(row+1, col).interior.colorindex = 4
            xlApp.ActiveSheet.Cells(row+1, col).Value = "QA_count is the same"

        else:
            xlApp.ActiveSheet.Columns.AutoFit()     

            xlApp.ActiveSheet.Cells(row+1, col+1).interior.colorindex = 3   # 3 is a bright red
            xlApp.ActiveSheet.Cells(row+1, col+1).Font.Bold = True
            xlApp.ActiveSheet.Cells(row+1, col).Font.Bold = True
            xlApp.ActiveSheet.Cells(row+1, col+1).Value = count3
            xlApp.ActiveSheet.Cells(row+1, col).interior.colorindex = 3
            xlApp.ActiveSheet.Cells(row+1, col).Value = "QA_count is NOT the same"

        row=1
        col+=2

    
    saved = str(excel_file_directory) + "\\" + str(name1) + "_" + str(date_time)      # makes the Excel file name
    wb.SaveAs(saved)                                                    # all saved to wb
    arcpy.AddWarning("Excel now saved to: " + (saved))
            
except:
    arcpy.AddWarning("You have not input the correct parameters.")
    

```
### Update feature classes on SDE
```
'''

Purpose:
Updates feature classes and archives the replaced feature classes.

- makes back up copies of the target feature classes to be updated and appends today's date their name
- checks to see back up copies exist and deletes the rows of the to be replaced feature classes
- appends in the rows from the new feature classes to update the old feature classes
- the old feature classes are then archived
'''

import arcpy, datetime, os, sys
from time import strftime
arcpy.env.overwriteOutput = True

from_path = r"Database Connections\OFFSETS_DATA@spatprod.sde"                  #Location of updated OFFSETS data
SDE_PATH1 = r"Database Connections\OFFSETS_DATA@spattest.sde"                  #Location of Offsets data to be replaced
SDE_PATH2 = r"Database Connections\OFFSETS_DATA@gisprod.sde"                   #Location of Offsets data to be replaced
ARCHIVE = r"Database Connections\archive_sde@spatprod.sde"                     #Location of replaced Offsets data to be archived

mylist = []                                                                       
today = datetime.date.today()
mylist.append(today)
date_time = str(today)
date_time = date_time.replace("-", "")

log = "OFFSETS_DELETE_REPLACE.txt"

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, log)
sys.stdout = writer

print "Start time", strftime('%a, %d %b %Y %H:%M:%S')
print "Today's date for archive:", date_time

def del_rows(FC):
    '''Delete rows from a geodatabase'''
    arcpy.DeleteRows_management(FC)

def get_row_count(FC):
    '''Get row count from a geodatabase'''
    row_count = int(arcpy.GetCount_management(FC).getOutput(0)) 
    return row_count

offsets_datasets = ['OFFSETS_DATA.OFFSET_SITE','OFFSETS_DATA.OFFSET_SITE_PART', 'OFFSETS_DATA.OFFSET_RELATED_SITE']

append_method =  "TEST", "", ""

lookup1 = {'OFFSET_SITE':[os.path.join(SDE_PATH1, 'OFFSETS_DATA.OFFSET_SITE'), append_method],
          'OFFSET_SITE_PART':[os.path.join(SDE_PATH1, 'OFFSETS_DATA.OFFSET_SITE_PART'), append_method],
          'OFFSET_RELATED_SITE':[os.path.join(SDE_PATH1, 'OFFSETS_DATA.OFFSET_RELATED_SITE'), append_method]}

lookup2 = {'OFFSET_SITE':[os.path.join(SDE_PATH2, 'OFFSETS_DATA.OFFSET_SITE'), append_method],
          'OFFSET_SITE_PART':[os.path.join(SDE_PATH2, 'OFFSETS_DATA.OFFSET_SITE_PART'), append_method],
          'OFFSET_RELATED_SITE':[os.path.join(SDE_PATH2, 'OFFSETS_DATA.OFFSET_RELATED_SITE'), append_method]}
print
for offsets in offsets_datasets:
    for key1 in lookup1:        

        if key1 == offsets.split('.')[1]:
            print "Process for:", SDE_PATH1, key1
            sde_path1 = lookup1[key1][0]                    

            if arcpy.Exists(sde_path1): 
                todays_date_offset1 = sde_path1 + "_" + str(date_time)      
                arcpy.Copy_management(sde_path1, todays_date_offset1, "Table")
                print sde_path1, "copied to: ", todays_date_offset1
            else:
                print sde_path1, " is missing"              

            if arcpy.Exists(todays_date_offset1):       
                fm = lookup1[key1][1]                       
                ori_dataset = os.path.join(from_path, offsets)
                del_rows(sde_path1)
                print "row count:", get_row_count(sde_path1)
                arcpy.Append_management(ori_dataset, sde_path1, *fm)  
                print  sde_path1.split('.')[2] + ' \t\t--'+ str(get_row_count(sde_path1)) + ' Rows appended'
            else:
                print todays_date_offset1, " does not exist"                

            todays_date_archive_offset = ARCHIVE + "\\" + offsets + "_" + str(date_time)
            arcpy.Copy_management(todays_date_offset1, todays_date_archive_offset, "Table")
            print "Copied: ", todays_date_offset1, "to", todays_date_archive_offset

            if todays_date_offset1 == sde_path1 + "_" + str(date_time):
                arcpy.Delete_management(todays_date_offset1)
                print "Deleted:", todays_date_offset1
print
for offsets in offsets_datasets:
    for key2 in lookup2:

        if key2 == offsets.split('.')[1]:
            print "Process for:", SDE_PATH2, key2
            
            sde_path2 = lookup2[key2][0]
            fm = lookup2[key2][1]                       
            ori_dataset = os.path.join(from_path, offsets)            
            del_rows(sde_path2)
            print "row count:", get_row_count(sde_path2)                        
            arcpy.Append_management(ori_dataset, sde_path2, *fm)  
            print  sde_path2.split('.')[2] + ' \t\t--'+ str(get_row_count(sde_path2)) + ' Rows appended'

print
print 'Complete:', strftime('%a, %d %b %Y %H:%M:%S')                
   
```
### Add headers to wind rasters
```
'''
Mark Bradley

Spatial data source: 
https://data.csiro.au/dap/landingpage?pid=csiro%3AWind_Speed

Program process:
1.) Changes the extension from *.byt to *.rst
2.) Adds a header file to each raster
3.) Calculates the mean long term average from time-series 1975-2015.

To scale the byte Digital Numbers (DN) back to wind speed the equation is:
Wind speed (m/s) = DN / 15.875.

'''
import arcpy
from arcpy import env
from arcpy.sa import *
arcpy.CheckOutExtension("Spatial")
arcpy.env.overwriteOutput = True
from time import strftime
import os, sys, shutil, time
from os import rename
from time import strftime
startTime = time.time()

directory = os.getcwd()
extension1 = '.rst'
extension2 = '.hdr'
header = 'Aust_Wind_byte_1km_Arc_header.hdr'
template_header = directory + '\\' + header
cell_size = "0.01"
arcpy.env.cellSize = cell_size 

print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
print

def rename_extension():
    for path, subdirs, files in os.walk(directory):
        count=0
        for filename in files:            
            length = len(filename)
            if len(filename) == 25:
                count+=1
                new_name= filename[:-4] + extension1
                path_filename = directory + '\\' + filename
                path_new_name = directory + '\\' + new_name         
                os.rename(path_filename, path_new_name)
        print 'Changed the raster extensions to *.rst', '\n', \
              'Total files: ' , count, ' : Cumulative seconds: ', time.time() - startTime
rename_extension()
print

def header_copies():
        for path, subdirs, files in os.walk(directory):
            count=0
            for filename in files:
                length = len(filename)
                if len(filename) == 25:
                    count+=1
                    header_name = filename[:-4] + extension2                
                    path_new_name = directory + '\\' + header_name
                    shutil.copyfile(template_header, path_new_name)
            print 'Added a new header per template to each raster', '\n', \
            'Total files: ', count, ' : Cumulative seconds: ', time.time() - startTime
header_copies()
print

def mean_raster():
    arcpy.env.workspace = directory           
    rasterset = arcpy.ListRasters("**","ALL")
    count=0
    for raster in rasterset:
        count+=1
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
        mean_raster.save(directory + "//" + "LTA_mean")
        print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
    print "Total,", count, "rasters processed", time.time() - startTime
mean_raster()

print "End time: ", strftime('%a, %d %b %Y %H:%M:%S')

```
### Produce Month Mean Long Term Average Ground Speed Wind Grids
```
'''
Mark Bradley

NOT TESTED YET - DO NOT USE!

Program purpose:
Produces the month long term average rasters for ground speed wind.

Spatial data source: 
https://data.csiro.au/dap/landingpage?pid=csiro%3AWind_Speed

Program process:
1.) Changes the extension from *.byt to *.rst
2.) Adds a header file to each raster
3.) Calculates the month mean long term average from time-series 1975-2015.

To scale the byte Digital Numbers (DN) back to wind speed the equation is:
Wind speed (m/s) = DN / 15.875.

'''
import arcpy
from arcpy import env
from arcpy.sa import *
arcpy.CheckOutExtension("Spatial")
arcpy.env.overwriteOutput = True
from time import strftime
import os, sys, shutil, time
from os import rename
from time import strftime
startTime = time.time()

directory = os.getcwd()
extension1 = '.rst'
extension2 = '.hdr'
header = 'Aust_Wind_byte_1km_Arc_header.hdr'
template_header = directory + '\\' + header
arcpy.env.workspace = directory
cell_size = "0.01"
arcpy.env.cellSize = cell_size

YEARS = ['1975', '1976', '1977', '1979', '1978', '1979', '1980', '1981', '1982',
         '1983', '1984', '1985', '1986', '1988', '1989', '1990', '1991', '1992',
         '1999', '2000', '2001', '2002', '2003', '2004', '2005', '2006', '2007',
         '2008', '2009', '2010', '2011', '2012', '2013']

MONTHS = ['12', '11', '10', '09', '08', '07', '06', '05', '04', '03', '02', '01']

print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
print

def rename_extension():
    for path, subdirs, files in os.walk(directory):
        count=0
        for filename in files:            
            length = len(filename)
            if len(filename) == 29:
                count+=1
                new_name= filename[:-4] + extension1
                path_filename = directory + '\\' + filename
                path_new_name = directory + '\\' + new_name         
                os.rename(path_filename, path_new_name)
        print 'Changed the raster extensions to *.rst', '\n', \
              'Total files: ' , count, ' : Cumulative seconds: ', time.time() - startTime
rename_extension()
print

def header_copies():
        for path, subdirs, files in os.walk(directory):
            count=0
            for filename in files:
                length = len(filename)
                if len(filename) == 29:
                    count+=1
                    header_name = filename[:-4] + extension2                
                    path_new_name = directory + '\\' + header_name
                    shutil.copyfile(template_header, path_new_name)
            print 'Added a new header per template to each raster', '\n', \
            'Total files: ', count, ' : Cumulative seconds: ', time.time() - startTime
header_copies()
print

def mean_raster():
    arcpy.env.workspace = directory           
    rasterset = arcpy.ListRasters("**","ALL")
    count=0
    for raster in rasterset:
        count+=1
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
        mean_raster.save(directory + "//" + "LTA_mean")
        print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
    print "Total,", count, "rasters processed", time.time() - startTime
mean_raster()
print

def LTA_month():
    
    for year in YEARS:
        for month in MONTHS:

            # DECEMBER 12
            if month == str(12):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "dec_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime

            # NOVEMBER 11
            if month == str('11'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "nov_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime
  
            # OCTOBER 10
            if month == str('10'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "oct_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime
            
            # SEPTEMBER 09
            if month == str('09'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "sep_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime

           # AUGUST 08
            if month == str('08'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "aug_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime

            # JULY 07
            if month == str('07'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "jul_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime

            # JUNE 06
            if month == str('06'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "jun_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime


            # MAY 05
            if month == str('05'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "may_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime


            # APRIL 04
            if month == str('04'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "apr_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime
            

            # MARCH 03
            if month == str('03'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "mar_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime


            # FEBRUARY 02
            if month == str('02'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "feb_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime


            # JANUARY 01
            if month == str('01'):
                target = year + month
                rasterset = arcpy.ListRasters('*' + target + '*', "ALL")
                count=0
                for raster in rasterset:
                    count+=1
                    mean_raster = CellStatistics(rasterset, "MEAN", "DATA")
                    mean_raster.save(directory + "//" + "jan_lta_mean")
                    print "Processing mean", raster, "cumulative seconds: ", time.time() - startTime
            print "Total,", count, "rasters processed", time.time() - startTime

LTA_month()
print
print "End time: ", strftime('%a, %d %b %Y %H:%M:%S')

```

### Convert CAD *.dwg files to Geodatabases to Shapefiles
```
'''
Mark Bradly
Convert_CAD_to_Geodatabases_to_Shapefiles.py

Requirements:
ArcGIS

Purpose:
Converts a directory of CAD *.dwg files to a directory of individual geodatabase files to then convert them to a directory of shapefiles

- Logs all prints
- Creates geodatabase and shapes folders
- Reads the dwgs files and converts to gdb
- Reads the dbf files and converts to shapefiles

How to use:
Run this script where you want the output folders.
Change input dwg folder directory as necessary.

Note: re-running the script will delete the output folders. This ensures a clean slate on output.

'''

import os, sys, shutil, time, glob, arcpy
from datetime import datetime
from time import strftime
from arcpy import env

building_dwgs = r"C:\Users\Mark\Desktop\Image_Files\Buildings" # change dwg input directory here
cwd = os.getcwd()
geodatabase = cwd + "\\" "geodatabase"
shapes = cwd + "\\" "shapes"
ext = ".dwg"
log = "DWG_to_GDB_to_SHP.txt"

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, log)
sys.stdout = writer
print
print 'Started: ', strftime('%a, %d %b %Y %H:%M:%S')

if os.path.exists(geodatabase):
    shutil.rmtree(cwd + "\\" "shapes")
    print 'geodatabase folder deleted: ', geodatabase    
if not os.path.exists(geodatabase):
    time.sleep(3)
    os.makedirs(geodatabase)
    print 'geodatabase folder created: ', geodatabase
   
if os.path.exists(shapes):
    shutil.rmtree(shapes)
    print 'shapes folder deleted: ', shapes    
if not os.path.exists(shapes):
    time.sleep(3)
    os.makedirs(shapes)
    print 'shapes folder created: ', shapes
print    
for path, subdirs, items in os.walk(building_dwgs):    
    for names in items:
        if names.endswith(ext):
            source = path + "\\" + names
            geo = names + ".gdb"
            geopath = geodatabase + "\\" + geo
            print 'Reading: ', source
            arcpy.CreateFileGDB_management(geodatabase, geo)
            print
            print 'Created geodatabase: ', geo
            print
            arcpy.CADToGeodatabase_conversion(source, geopath, names, "1000", "")
            print 'Converted CAD', source, 'to Geodatabase', geopath + "\\" + names
            print

            shapes_path = shapes + "\\" + names
            if not os.path.exists(shapes_path):
                time.sleep(3)
                os.makedirs(shapes_path)
                print 'Shapes directory path folders', names, 'created'
                try:
                    env.workspace = geopath
                    parts = ['Polyline', 'Polygon', 'Point', 'Multipatch', 'Annotation']
                    for p in parts:                                          
                        arcpy.FeatureClassToShapefile_conversion(p, shapes_path)
                        print 'Converted: ', geopath, 'to', shapes_path + "\\" + names + ".shp" + "\\" + p
                        
                except:
                    print 'May be missing annotation!'
                    print
print 'Completed: ', strftime('%a, %d %b %Y %H:%M:%S')
```

### Extract ERMapper Vector Path/Row Dates 
```

'''
Mark Bradley
Extract.py

Program Purpose:
- Reads ERMapper Landsat Satellite vector files and extracts the pertinent tile, path, row and dates data
to a single Excel document.
- Could be used to extract data from any readable file format.

Program Use:
- No editing of the script.
- Simply run this script in the same folder as the erv bnd files.

Output:
All output files in: CurrentWorkingDirectory\Median_Dates
Creates 28 tile worksheet: Dates.xls

'''

import os, os.path, sys, csv, glob, time, xlwt, xlrd, shutil
from datetime import datetime
from time import strftime

print 'wait...'

cwd = os.getcwd()
log = cwd + '\median_dates_log.txt'
output = cwd + "\\" + "Dates"
saved = output + "\Dates.xls"

TILES = ['sd52', 'sd53', 'se51', 'sd54' ,'se52', 
         'se53', 'se54', 'se55', 'sf55', 'sg50',
         'sg55', 'sg56', 'sh50', 'sh51', 'sh52',
         'sh53', 'sh54', 'sh55', 'sh56', 'si50',
         'si51', 'si53', 'si54', 'si55', 'si56',
         'sj54', 'sj55', 'sk55']

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, log)
sys.stdout = writer

print strftime('%a, %d %b %Y %H:%M:%S')
print

if os.path.exists(output):
    shutil.rmtree(output)
    print output, 'deleted'
if not os.path.exists(output):
    time.sleep(3)
    os.makedirs(output)
    print output, 'created'
    print

def read_extract():
    for t in TILES:
        tile_texts = output + "\\" + t + ".txt"
        Median_Dates = output + "\\" + "Dates.xls"             
        with open(tile_texts, 'w') as header_line:
            header_line.write("Tile, PathRow, Primary, Secondary" + os.linesep )
            header_line.close()
            count=0
            for bnd_files in glob.glob("*bnd"):
                count+=1
                tiles = bnd_files[11:-9]
                if tiles == t:
                    bnds = open(bnd_files)
                    count1=0
                    for line in iter(bnds):
                        count1+=1
                        curr_line = str(line)
                        if curr_line.find("polygon") >= 0:
                            start = curr_line.find("(\"") 
                            end = curr_line.find("\",", start) 
                            extract_info = str(curr_line[start+2:end])                       
                            if len(extract_info) > 10:
                                tile_lines = tiles + ' ' + extract_info                            
                                for text_files in (f for f in os.listdir(output) if f.endswith("txt")):                                
                                    if tile_lines[:4] == text_files[:-4]:
                                        comma_tile_lines = tile_lines.replace(" ", ",")
                                        count2=0
                                        for lines in comma_tile_lines:
                                            count2+=1                                    
                                        with open(tile_texts, 'a') as full_written:
                                            full_written.write(str(comma_tile_lines) + os.linesep)
                                            full_written.close()                          
                    print t, 'erv file:', '\t', count1, '\t', 'lines read.', '\n', \
                          '\t', '\t', count2, 'lines extracted.', '\n'   
    print 'Total:', count, 'erv files converted to text.'
    print
    excel_merge()

def excel_merge():
    workbook = xlwt.Workbook()
    count4=0
    for tile_texts in glob.glob(output + "/*.txt"):
        count4+=1
        print tile_texts, 'processed...'
        (file_path, file_name) = os.path.split(tile_texts)
        (file_short_name, file_extension) = os.path.splitext(file_name)
        worksheet = workbook.add_sheet(file_short_name)
        reader = csv.reader(open(tile_texts, 'rb'))
        for rowx, row in enumerate(reader):
            for colx, value in enumerate(row):
                worksheet.write(rowx, colx, value)
    workbook.save(saved)
    print
    print count4, 'worksheets added to:', '\n', \
          saved,'\n', \
          'Complete:', strftime('%a, %d %b %Y %H:%M:%S')
    print
read_extract()
```

### Get Latest LandSat Date

```
'''
Mark Bradley
Latest_Date.py

Program purpose:
Enables rapid latest Landsat aquisition date derived from the Extract.py text outputs.

Program use:
- No editing of the script.
- First run Extract.py in same folder as the erv bnd files.
- Next run Latest_Date.py in same folder as the erv bnd files.

Output:
Output files in: CurrentWorkingDirectory\Latest_Dates

'''
import os, sys, csv, glob, shutil, time, xlwt, xlrd
from datetime import datetime
from time import strftime

cwd = os.getcwd()
log = cwd + '\latest_date_log.txt'
output = cwd + "\\" +  "Latest_Date"
read_folder = cwd + "\\" + "Median_Dates"
filename = output + "\\" + "Latest_Date.txt"
saved = output + "\Latest_Date.xls"

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, log)
sys.stdout = writer

print strftime('%a, %d %b %Y %H:%M:%S')
 
try:
    if not os.path.exists(read_folder):
        sys.exit("Error message")
    else:
        os.path.exists(read_folder)        
       
        if os.path.exists(output):
            shutil.rmtree(output)
            print 'Latest_Date folder deleted'
        if not os.path.exists(output):
            time.sleep(3)
            os.makedirs(output)
        print 'Latest_Date folder created'
        print

        count=0
        read_files = glob.glob(read_folder + "/*.txt")
        with open(filename, "w") as out:
            count+=1
            for f in read_files:
                print count, f
                count+=1
                with open(f, "rb") as infile:
                    out.write(infile.read())
                    out.close
        print            
        print filename, 'created'

        f = open(filename, "r+")
        d = f.readlines()
        f.seek(0)
        count=0
        f.write("Tile, PathRow, Primary, Secondary" + os.linesep )
        for i in d:
            count+=1
            if len(i) < 33:
                f.write(i)
        print
        count1 = count
        print count1, "lines read in", filename
        f.truncate()
        f.close()
        f = open(filename, "r+")
        d = f.readlines()
        f.seek(0)
        count=0
        for i in d:
            count+=1
        count2 = count
        print count2, 'clean lines written in ', filename
        f.close()
        print

        workbook = xlwt.Workbook()
        count4=0
        for tile_texts in glob.glob(output + "/*.txt"):        
            count4+=1
            print tile_texts, 'processed...'
            (file_path, file_name) = os.path.split(tile_texts)
            (file_short_name, file_extension) = os.path.splitext(file_name)
            worksheet = workbook.add_sheet(file_short_name)
            reader = csv.reader(open(tile_texts, 'rb'))
            for rowx, row in enumerate(reader):
                for colx, value in enumerate(row):
                    worksheet.write(rowx, colx, value)
        workbook.save(saved)        
        print saved, '\n',\
              strftime('%a, %d %b %Y %H:%M:%S')
        print  
except:
    print "Error: first run the ERV_Extract.py script!"

```

### Add Folder Names to Shapefiles
```
'''
Mark Bradley
AddFolderNamesToShapefiles.py

Program use:
- Iterates over many folders and adds folder name to shapefiles' fields on whatever field name you want.

How to use:
- Run script anywhere you like.
- Set the DIRECTORY to where you have your shapefiles to process. 
- Change the FIELDNAME to whatever you want.

'''
import arcpy, os
from datetime import datetime
from time import strftime
from arcpy import env 
arcpy.env.overwriteOutput = True

DIRECTORY = r"target\\" # make a folder called target and copy shapefile into it.
FIELDNAME = "add_your_name_here"

def add_fieldnames_and_populate_with_foldernames():
    print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
    print
    print
    countA=0
    for dirpath, dirnames, filenames in os.walk(DIRECTORY):
        countA+=1
        foldername = dirpath[8:]
        env.workspace = DIRECTORY + "//" + foldername
        shapes = arcpy.ListFeatureClasses("*", "all")
        countB=0
        for shape in shapes:    
            countB+=1
            print 'foldername: ', foldername, 'contains', 'shapefile:', shape
            arcpy.AddField_management(shape,FIELDNAME,"Text","20","20","","","NULLABLE","NON_REQUIRED","")
            arcpy.CalculateField_management("" + shape, FIELDNAME, foldername , "PYTHON", "")
            
    print
    print 'Total:', countA, 'foldernames'
    print
    print "Complete: ", strftime('%a, %d %b %Y %H:%M:%S')
add_fieldnames_and_populate_with_foldernames()
```

### Add Field Name and Populate Rows with Folder Names
```
'''
Program use:
- Iterates over many folders and adds the folder names to the rows of a named field in shapefiles.

How to use:
- Run script anywhere you like.
- Set the DIRECTORY to where you have your shapefiles to process. 
- Change the FIELDNAME to whatever you want.

The directory structure will need to be changed to suit your requirements.

'''
import arcpy, os
from datetime import datetime
from time import strftime
from arcpy import env 
arcpy.env.overwriteOutput = True

CWD = os.getcwd()
DIRECTORY = "target"
FIELDNAME1 = "name_here1"
FIELDNAME2 = "name_here2"

def add_fieldnames_and_populate_with_foldernames():
    print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
    countA=0
    for dirpath, dirnames, filenames in os.walk(DIRECTORY):
        countA+=1
        foldername = dirpath[7:]       
        env.workspace = DIRECTORY + '\\' + foldername
        work = env.workspace
        fc_tables = arcpy.ListFeatureClasses()
        for fc in fc_tables:
            print FIELDNAME1, CWD + "\\" + work, fc
            arcpy.AddField_management(fc,FIELDNAME1,"TEXT")
            arcpy.CalculateField_management(fc, FIELDNAME1, foldername, "PYTHON")
            print FIELDNAME2, CWD + "\\" + work, fc
            arcpy.AddField_management(fc,FIELDNAME2,"Text")
            arcpy.CalculateField_management(fc, FIELDNAME2, '"' + fc[:-4] + '"', "PYTHON", "")         
    print
    print 'Total:', countA, 'foldernames'
    print
    print "Complete: ", strftime('%a, %d %b %Y %H:%M:%S')
add_fieldnames_and_populate_with_foldernames()
```

### Renames Folders and Folders With Spaces to Single Folder Names
```
Mark Bradley
Rename_Folders.py

Purpose: Removes gaps in folder names and renames them to be shorter and easier.

############################
Renames the folders:

Avg Air Temperature
Open-Pan Evaporation
Productivity
Rainfall
Starting TSMD (Water)

to:

avgt
evap
npp
rain
tsmd
##############################
'''
import os, sys
from os import listdir
from datetime import datetime
from time import strftime

class log_maker: # Log File section
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'w')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()    # Change log file name if necessary
writer = log_maker(sys.stdout, 'Rename_Folders.txt') 
sys.stdout = writer

cwd = os.getcwd()
print "You are here: " , cwd
print

new_avgt = "Avg" + ' ' + "Air" + ' ' + "Temperature"
new_evap = "Open-Pan" + ' ' + "Evaporation"
new_prod = "Productivity"
new_rain = "Rainfall"
new_tsmd = "Starting TSMD" + ' '  + "(Water)"

print "Folder: ", new_avgt, "...to become: avgt"
print "Folder: ", new_evap, "...to become: evap"
print "Folder: ", new_prod, "...to become: npp"
print "Folder: ", new_rain, "...to become: rain"
print "Folder: ", new_tsmd, "...to become: tsmd"
print
print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
print

# ALL 37 TILES
TILES = ['sd52', 'sd53', 'sd54', 'se51', 'se52', 'se53', 'se54', 'se55', 'sf50', 'sf51', 'sf52', 'sf53', 'sf54', 'sf55', 'sg50', 'sg51', 'sg52', 'sg53', 'sg54', 'sg55', 'sg56', 'sh50', 'sh51', 'sh52', 'sh53', 'sh54', 'sh55', 'sh56', 'si50', 'si51', 'si53', 'si54', 'si55', 'si56', 'sj54', 'sj55', 'sk55']
for t in TILES:

    old_path1 = str(cwd + "\\" + t + "\\" + new_avgt)
    new_path1 = str(cwd + "\\" + t + "\\" + "avgt")

    old_path2 = str(cwd + "\\" + t + "\\" + new_evap)
    new_path2 = str(cwd + "\\" + t + "\\" + "evap")

    old_path3 = str(cwd + "\\" + t + "\\" + new_prod)
    new_path3 = str(cwd + "\\" + t + "\\" + "npp")

    old_path4 = str(cwd + "\\" + t + "\\" + new_rain)
    new_path4 = str(cwd + "\\" + t + "\\" + "rain")

    old_path5 = str(cwd + "\\" + t + "\\" + new_tsmd)
    new_path5 = str(cwd + "\\" + t + "\\" + "tsmd")
    
    if os.path.exists(old_path1):
        os.rename(old_path1, new_path1)
        print old_path1, new_path1, ' renamed!'

    if os.path.exists(old_path2):
        os.rename(old_path2, new_path2)
        print old_path2, new_path2, ' renamed!'

    if os.path.exists(old_path3):
        os.rename(old_path3, new_path3)
        print old_path3, new_path3, ' renamed!'

    if os.path.exists(old_path4):
        os.rename(old_path4, new_path4)
        print old_path4, new_path4, ' renamed!'

    if os.path.exists(old_path5):
        os.rename(old_path5, new_path5)
        print old_path4, new_path5, ' renamed!'
        
print        
print 'Process ended: ', strftime('%a, %d %b %Y %H:%M:%S')
```

### Clean File Names to Enable Further Script Processing
```
'''
Mark Bradley
Clean_Filenames.py

Will clean unwanted characters out of files such as hyphens and spaces.
Add new replace commands as required. Can be used on shapefiles too.
'''
import os, sys
from os import rename

directory = (r'Your_directory_here') # change directory here.

def clean_filenames:   
   with open("files_list.txt", "w") as a: 
       for path, subdirs, files in os.walk(directory):
          for filename in files:
              f = os.path.join(path, filename)
              print 'before!', f              
              one = filename.replace(" ","_") # Add/change characters here.
              two = one.replace("._", "_")
              three = two.replace("-", "_")
              f2 = os.path.join(path, three)
              print 'after!', f2
              os.rename(f, f2)
clean_filenames()
```

### More Shapefile Stuff
```
'''
Mark Bradley
Code snippets
'''
# splits table on a unique set of values.
# to be able to use unique sets to split a table you first need to create a unique set field.
# in this example sd52_clear and sd52_reveg is a unique set of epoochs 72 to 12

extention = ".dbf"
dbf_convert = "folder you are working in!"
def SplitTable():
    try:
       arcpy.env.overwriteOutput = True
       extension = "dbf"
       print "Split table work to start."
       for dbf_input_table in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
           field = 'UNIQUE'
           values = [row[0] for row in arcpy.da.SearchCursor(dbf_input_table,(field))]
           attribute_types = set(values)
           for attribute in attribute_types:
               where_clause = (""" "UNIQUE" = '""" + attribute + """'""") 
               out_feature_class = dbf_files + "\\" + str(attribute) + ".dbf"
               arcpy.TableSelect_analysis(dbf_input_table, out_feature_class, where_clause)
       print "Split table work complete."
    except:
        print "Oh no, it crashed at the Split Table stage!"
SplitTable()

# runs through a field and removes duplicates thereby removing
# corresponding rows across all of the table/s fields.


def RemoveDuplicates():
    try:
        arcpy.env.overwriteOutput = True
        print 'Deleting any duplicates to ensure clear tabulated data.'
        features = glob.glob("dbf_convert/dbf_files/*.dbf") # change folder here.
        for feature in features:
            arcpy.DeleteIdentical_management(feature, "Field1", "", "0")
        print 'Completed deleting duplicates to ensure clear tabulated data.'
    except:
        print "Oh no, it crashed at the stage of removing possible duplicates!"
RemoveDuplicates()

'''
Two examples of updating rows in dbf.
'''

try:
    extention = ".dbf"

  # typical update of rows of one field's values to another.
    
    def PopulateRows():
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:        
                row.CPN_OUT = (row.Field3)
                cur.updateRow(row)            
            del row
        del cur

 # an example of equal and less than to change values.
 
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
        cur = arcpy.UpdateCursor(feature)
        for row in cur:
            if row.YEAR == 1900 or row.YEAR <= 1970:
                row.YEAR = (row.YEAR + 2100) - 2000
                cur.updateRow(row)            
            del row
        del cur
except:
    print "Failed to update your rows."


# in this example minus and percent are being calculated.
# for simple addition and subtraction the field calculator is not needed. 


def CalculateMinus_andPercentChange():
    try: 
        arcpy.env.overwriteOutput = True
        print 'Calculating the math into the tables.'
        features = glob.glob("dbf_convert/dbf_files/*.dbf") # change path/location here.
        for feature in features:
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                row.IN_OUT = (row.CPN_IN)- (row.CPN_OUT)
                cur.updateRow(row)
            del row
        del cur
        features = glob.glob("dbf_convert/dbf_files/*.dbf")
        for feature in features:
            arcpy.CalculateField_management(feature, "PerChange", "[IN_OUT] /( [CPN_IN]+ [CPN_OUT]) * 100", "VB", "")
        print 'Calculated the math into the tables.'
    except:
        print "Oh no, it crashed at the Calculate Plus/Minus and Percent Change math calculations stage!"
CalculateMinus_andPercentChange()
```

### Arcpy.da.Walk()
```
'''
Mark Bradley
Snippets
Requires ArcGIS10.1 with Service Pack 1 installed, or ArcGIS10.2.x or ArcGIS10.3.x

See:
http://resources.arcgis.com/en/help/main/10.1/index.html#//018w00000023000000

'''

import arcpy

# grids
# method 1

workspace = r'your_input_directory'

walk = arcpy.da.Walk(workspace, topdown=True, datatype="RasterDataset", type=['GRID'])   
for dirpath, dirnames, filenames in walk:

# method 2
for dirpath, dirnames, filenames in arcpy.da.Walk(workspace, topdown=True, datatype="RasterDataset", type=['GRID'])   

'''
or...
'''

# polygons
# method 1
walk = arcpy.da.Walk(workspace,datatype="FeatureClass",type="Polygon"):
for dirpath, dirnames, filenames in walk:
    
# method 2
for dirpath, dirnames, filenames in arcpy.da.Walk(workspace,datatype="FeatureClass",type="Polygon"):
```

### Find String in Target Files - Boyer Moore Horspool Algorithm
```
'''
Mark Bradley
Find_String_in_Target_Files.py

Very fast in finding strings - I know of no faster method!

DIRECTIONS

1.) Run this script in same folder as your target files: *.traget

2. ) Change the TARGET to desired target file type.

3.) Will output a log file to same folder of everything in the print statements.
'''
#!/usr/bin/python

import glob, sys, time, datetime
from time import strftime

startTime = time.time()
start_time = datetime.datetime.now()  
print "Start script: " + start_time.strftime("%Y-%m-%d %H:%M:%S")
print

PATTERN = raw_input("What is the string you want to find? ")
print "The string you are searching for is:", PATTERN
print
TARGET = raw_input("What is the file extension you want? Put in e.g. *.xml ")
print "The file extension you have chosen is:", TARGET
print
##PATTERN = "31bf3856ad364e35_10.0.16299.64_none_6e9e9dd63f73422a.manifest"
##TARGET = "*.xml" 
LOG = "Found_and_Negative_Log.txt"

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, LOG)
sys.stdout = writer

print 'Process started', strftime('%a, %d %b %Y %H:%M:%S')
print

def BoyerMooreHorspool(PATTERN, text):
    m = len(PATTERN)
    n = len(text)
    if m > n: return -1
    skip = []
    for k in range(256): skip.append(m)
    for k in range(m - 1): skip[ord(PATTERN[k])] = m - k - 1
    skip = tuple(skip)
    k = m - 1
    while k < n:
        j = m - 1; i = k
        while j >= 0 and text[i] == PATTERN[j]:
            j -= 1; i -= 1
        if j == -1: return i + 1
        k += skip[ord(text[k])]
    return -1

file_count=0
line_count=0
for item in glob.glob(TARGET):
    file_count+=1
    line_count+=1
    print 'File count: ', file_count, '|', item
    item_lines = open(item)
    line_count1=0
    found_count=0
    for lines in iter(item_lines):
        text = str(lines)
        line_count+=1
        line_count1+=1
   
        s = BoyerMooreHorspool(PATTERN, text)
        if s > -1:           
            found_count+=1
            print 'Line count: ', line_count1, '|', found_count, 'Pattern \"' + PATTERN + '\" found at position',s, \
                  'Cumulative seconds: ', time.time() - startTime

    print 'Total file lines:', line_count1, '|', 'Total negative lines: ', line_count1 - found_count
    print
print 'Total lines of all files: ', line_count - file_count
currentTime = datetime.datetime.now()  
elapsedTime = currentTime - start_time
print ' '
print currentTime.strftime("%Y-%m-%d %H:%M:%S")  
print 'Total Time Elapsed: ' + str(elapsedTime)
print ' '

```

### Zips
```
'''
Mark Bradley
unzip_extract_files.py

Purpose:
* Extracts all files from zips to same folder.
* Creates a Zip_Extract_Log.txt log file of the extracted zips with date and time.

Use:
* Copy this unzip_extract_files.py to a folder with zip files and run.

'''

import os, sys, zipfile, fnmatch
from datetime import datetime
from time import strftime
class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'Zip_Extract_Log.txt')
sys.stdout = writer
print
print 'Start time: ', strftime('%a, %d %b %Y %H:%M:%S')
print
cwd = os.getcwd()
pattern = '*.zip'
for root, dirs, files in os.walk(cwd):  
    for filename in fnmatch.filter(files, pattern):
        print 'Extracted: ', (os.path.join(root, filename))
        zipfile.ZipFile(os.path.join(root, filename)).extractall(cwd)     
print


'''
Mark Bradley
unzip_to_folders.py

Purpose:
* Unzips all zips to have the same folder name as the zip.
* Creates a Zip_Folder_Log.txt log file of the zipped and unzipped with date and time.
* Will not over-write existing unzipped folders.

Use:
* Copy this unzip_to_folders.py to a folder with zip files and run.
'''

import os, glob, sys, zipfile
from datetime import datetime
from time import strftime
class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'Zip_Folder_Log.txt')
sys.stdout = writer
print
print 'Start time: ', strftime('%a, %d %b %Y %H:%M:%S')
print
zip_files = glob.glob('*.zip')
for zip_filename in zip_files:
    unzipped = str(zip_filename[:-4])
    if not os.path.exists(unzipped):    
        dir_name = os.path.splitext(zip_filename)[0]
        os.mkdir(dir_name)
        zip_handler = zipfile.ZipFile(zip_filename, "r")
        zip_handler.extractall(dir_name)
        print zip_filename, " unzipped!"
    if os.path.exists(unzipped):
        print "Folder: ", unzipped, "- exists!"
print
print 'End time: ', strftime('%a, %d %b %Y %H:%M:%S')
print
```

### Timer for CMD
```
'''
Mark Bradley
Timer.py

This preface can be used to set up a date and time starter for any python script.
Change the START date and time to somewhere in the future.
Right click script and run and see what it does in the DOS window.
This script is best for CMD run scripts where black screens would otherwise show no progress.
'''

import os, glob, sys, datetime, time
START = datetime.datetime(2016, 9, 27, 11, 6, 00) # change your data and time here - year, month, day, minutes and seconds.
sys.path.append(r"path\tqdm-1.0")
import tqdm
from tqdm import *

# DO STUFF HERE AND INITIATE THE TIMER!!

print "Starting..."
while datetime.datetime.now() < START:            # date.datetime.now = this current date and time. 
     wait = datetime.datetime.now()
     time.sleep(1)                                # set to 1 second
     count_down = START - wait
     print "Current time: ", wait , "Count down: ", count_down
     for item in tqdm(range(59)):                 # set to 59 seconds, because this and the previous 1 second makes a minute!  
         time.sleep(1)
```

### Iterate Through Directories
```
'''
Mark Bradley
Go_Through_Directories.py
Will iterate through the folders on tile, theme and epoch.
Can be reused for any need where processing such combinations are required.
'''

import arcpy, sys, os, time
from datetime import datetime
from time import strftime
from arcpy import env 
arcpy.env.overwriteOutput = True

DIRECTORY = r"P:\path" # you could use os.getcwd and concatenate to folders ect
arcpy.CheckOutExtension("spatial") # calls license
arcpy.env.snapRaster = "P:\\lib\\dem\\aus" # sets window
arcpy.env.cellSize = 0.00025 # explicit cell size if 25m is required.

easi_25 = r"P:\lib\easi\easi25" # if easi correction is needed.
easi_25_name = "easi25" # if easi correction is needed.

print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')

### GLOBAL CONSTANTS SECTION #####
TARGET = r"path" 
DESTINATION = r"work" # Change destination folder here.
# Add/Remove tiles and years as necessary to procedure.
TILES = ['se51', 'sd54', 'se54', 'sh51', 'sh52', 'sh53', 'sd52', 'sd53', 'se55', 'sf55', 'sg50', 'sg55', 'sg56', 'sh50', 'sh55', 'sh56', 'si50', 'si51', 'si53', 'si54', 'si55', 'si56', 'sj54', 'sj55', 'sk55']
THEME = ['clear', 'reveg', 'xclear', 'xreveg']
EPOCHS = ['14', '13', '12', '11', '10', '09', '08', '07', '06', '05', '04', '02', '00', '98', '95', '92', '91', '89', '88', '85', '80', '77', '72']
###################################
count=0
print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
print

for th in THEME:
    if os.path.exists(th):
        shutil.rmtree(th)        
    if not os.path.exists(th):
        time.sleep(1)
        os.makedirs(th)        
    print
    print th, 'directory did not exist and now created'       
    for t in TILES:
        for yr in EPOCHS:                  
            input_directory = TARGET + "\\" + t + "\\" + th
            DIRS = TARGET + "\\" + t
            arcpy.env.workspace = input_directory
            raster_list = arcpy.ListRasters("*", "GRID")
            for r in raster_list:
                count+=1
                if r == th + yr:
                    tr = t + r
                    print tr

                    # do stuff here
                                      
print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
```

### Join Table
```
'''
Mark Bradley
JoinTable.py

* Code snippet
- Will join a shapefile or dbf table in ArcGIS on a unique key, in this example OID
'''

def TableJoin():
    try:
        print 'Table join work will take time. Be patient.'
        features = glob.glob("dbf_convert/dbf_files/*.dbf") # change directory here
        for feature in features:
            print "Processing ...wait."            
            trimmed = feature[:-14]            
            field = 'FIELD1'
            values = [row[0] for row in arcpy.da.SearchCursor(feature,(field))]
            for v in values:                
                tile = v[:-8]
                theme = v[5:-2]                             
                if theme == "clear":
                    clear_theme = theme
                if theme == "reveg":
                    reveg_theme = theme
                    clear_table = trimmed + tile + "_" + clear_theme + ".dbf"
                    reveg_table = trimmed + tile + "_" + reveg_theme + ".dbf"
                    arcpy.JoinField_management(clear_table, "OID", reveg_table, "OID", "")                    
    except:
        print "Failed to join."                    
TableJoin()
```

### List Shapefiles' Fields to Text and Convert to Excel
```
'''
Mark Bradley
ListShapefilesFieldsToTextConvertToExcel.py
'''
import arcpy, os, glob
from os import listdir
from os.path import isfile, join
from arcpy import env
import xlwt, xlrd
arcpy.env.overwriteOutput = True

DIRECTORY = r"target\\" # change name of target folder to what you want.
list_fields_text = "list_fields.txt"

for dirpath, dirnames, filenames in os.walk(DIRECTORY):
    foldername = dirpath[8:]
    env.workspace = DIRECTORY + "//" + foldername
    shapes = arcpy.ListFeatureClasses("*", "all")
    for shape in shapes:
        fieldList = arcpy.ListFields(shape)
        fieldnamelist = ""
        for field in fieldList:
            fieldnamelist = fieldnamelist + "_" + field.name
        setone = (str(foldername) + "," + str(shape) + "," + str(fieldnamelist))
        print setone
        with open(list_fields_text, "a") as a:
            a.write (str(foldername) + "," + str(shape) + "," + str(fieldnamelist))
            a.write(str()+ os.linesep)
            a.close()
mypath = "."
textfiles = [ join(mypath,f) for f in listdir(mypath) if isfile(join(mypath,f)) and '.txt' in  f]
print 'wait...'
def is_number(s):
    try:
        float(s)
        return True
    except ValueError:
        return False
for textfile in textfiles:
    f = open(textfile, 'r+')
    row_list = []
    for row in f:
        row_list.append(row.split(','))
    column_list = zip(*row_list)
    workbook = xlwt.Workbook()
    worksheet = workbook.add_sheet('Sheet1')
    i = 0
    for column in column_list:
        for item in range(len(column)):
            value = column[item].strip()
            if is_number(value):
                worksheet.write(item, i, float(value))
            else:
                worksheet.write(item, i, value)
        i+=1
    workbook.save(textfile.replace('.txt', '.xls'))
print 'Excel output complete'
```

### Make 37 Tile Folders
```
'''
Mark Bradley
Make_37_Folders.py

Code Snippet:
Run in directory where you want to create 37 folders.
'''

import os

TILES = ['sd52', 'sd53', 'sd54', 'se51', 'se52', 'se53',
         'se54', 'se55', 'sf50', 'sf51', 'sf52', 'sf53',
         'sf54', 'sf55', 'sg50', 'sg51', 'sg52', 'sg53',
         'sg54', 'sg55', 'sg56', 'sh50', 'sh51', 'sh52',
         'sh53', 'sh54', 'sh55', 'sh56', 'si50', 'si51',
         'si53', 'si54', 'si55', 'si56', 'sj54', 'sj55',
         'sk55']
for t in TILES:
    os.mkdir(t)
    print 'done'
```

### Climate Month Mean
```
'''
Mark Bradley
Climate_Month_Mean.py
'''
print
print 'wait...'
import arcpy, sys, os, shutil, time
from datetime import datetime
from time import strftime
from arcpy import env
from arcpy.sa import *
arcpy.CheckOutExtension("Spatial")
arcpy.env.overwriteOutput = True 
class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'month_long_term_average.txt')
sys.stdout = writer

print
print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
print

input_path = os.getcwd()
output = input_path + "\\" + "month_mean"

if os.path.exists(output):
    shutil.rmtree(output)
    print output, 'removed.'
if not os.path.exists(output):
    time.sleep(3)
    os.makedirs(output)
    print output, 'created for input of month long term grids.'
    print

snap_raster_loc = r"f:/aus"
cell_size = "0.01"
arcpy.env.snapRaster = snap_raster_loc
arcpy.env.extent = snap_raster_loc
arcpy.env.cellSize = cell_size    
month_rasters = output
arcpy.env.workspace = month_rasters


months = ['01', '02', '03', '04', '05',
          '06', '07', '08', '09', '10',
          '11', '12']

for month in months:
    input_path = os.getcwd()
    arcpy.env.workspace = input_path
    rasterset = arcpy.ListRasters("**" + month,"grid")
    count=0
    for rasters in rasterset:
        count+=1
        theme = rasters[:-4]
    if rasters.endswith("12"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '12')
        print count, 'grids calculated for December long term average created.'
        print
    if rasters.endswith("11"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '11')
        print count, 'grids calculated for November long term average created.'
        print
    if rasters.endswith("10"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '10')
        print count, 'grids calculated for October long term average created.'
        print
    if rasters.endswith("09"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '09')
        print count, 'grids calculated for September long term average created.'
        print
    if rasters.endswith("08"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '08')
        print count, 'grids calculated for August long term average created.'
        print
    if rasters.endswith("07"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '07')
        print count, 'grids calculated for July long term average created.'
        print
    if rasters.endswith("06"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '06')
        print count, 'grids calculated for June long term average created.'
        print
    if rasters.endswith("05"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '05')
        print count, 'grids calculated for May long term average created.'
        print
    if rasters.endswith("04"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '04')
        print count, 'grids calculated for April long term average created.'
        print
    if rasters.endswith("03"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '03')
        print count, 'grids calculated for March long term average created.'
        print
    if rasters.endswith("02"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '02')
        print count, 'grids calculated for February long term average created.'
        print
    if rasters.endswith("01"):                       
        mean_raster = CellStatistics(rasterset, "MEAN", "DATA")            
        mean_raster.save(output + "//" + theme + '01')
        print count, 'grids calculated for January long term average created.'
        print
print 'All long term average month grids now created.'
print
print "End time: ", strftime('%a, %d %b %Y %H:%M:%S')
print
    
```

### Update Geodatabase Example
```
'''
Mark Bradley
Update_Geodatabase.py
Updates rows in Plantings of tax geodatabase
'''
import os, sys, arcpy, arcgisscripting # import modules
gp = arcgisscripting.create(10.1)
from datetime import datetime
from time import strftime
rows = arcpy.UpdateCursor("P:path//target.gdb//target")
count = 0
list = []
edit1 = "The "
edit2 = "s"
edit3 = " Energy Ltd."
list.sort()
for row in rows:
    count += 1
    if ((row.property) == 'Meadow'):
        row.property = (edit1 + row.property + edit2)
        rows.updateRow(row)
        print 'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S')
    else:
        ((row.property) == 'The Meadows')
        row.property = row.property
        rows.updateRow(row)
        print  'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S')
del row
list.sort()
for row in rows:
    count += 1
    if ((row.claim) == 'Woodside'):
        row.claim = (row.claim + edit3)
        rows.updateRow(row)
        print 'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S')            
    if ((row.claim) == 'Woodside Energy Ltd.'):
        row.claim = row.claim
        rows.updateRow(row)
        print 'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S')
```

### Reading Text to Output Excel
```
from __future__ import absolute_import
try:
    from cStringIO import StringIO
except ImportError:
    from StringIO import StringIO
import xlrd
from xlrd import open_workbook
def workbook_to_reader(xlwt_wb):
    """
        convert xlwt Workbook instance to an xlrd instance for reading
    """
    fh = StringIO()
    xlwt_wb.save(fh)
    # prep for reading
    fh.seek(0)
    return xlrd.open_workbook(file_contents=fh.read())
import arcpy, os, os.path, shutil, time, sys, glob, sys, csv
sys.path.append(r"C:\Python279\Lib\site-packages\jdcal-1.0")
sys.path.append(r"C:\Python279\Lib\site-packages\openpyxl-2.2.3")
import jdcal, xlrd
sys.path.append(r"C:\Python279\Lib\site-packages\XlsxWriter-0.7.3")
import xlsxwriter
sys.path.append(r"C:\Python279\Lib\site-packages\xlwt")
import xlwt
from xlsxwriter.workbook import Workbook
from openpyxl.workbook import Workbook as openpyxlWorkbook
from datetime import datetime
from time import strftime
arcpy.ImportToolbox("C:/software/arcgis/TOOLS/Excel_and_CSV_Conversion_Tools/ExcelTools/Excel and CSV Conversion Tools.tbx")

def long_lines():
    f = "output"
    if os.path.exists(f):
        shutil.rmtree(f)
        print 'Output folder deleted'
    if not os.path.exists(f):
        time.sleep(3)
        os.makedirs(f)
    print 'Output folder created'
    flist = glob.glob("*.txt")
    file_count=0
    for files in flist:
        file_count+=1
        open_files = open(files, 'r')
        line_count=0
        with open(f + "\\" + "new_" + str(files), 'a') as new_line:
            new_line.write("Tile, PathRow, Primary,Secondary" + os.linesep )
        for lines in open_files:
            line_count+=1
            if len(lines)> 10:
                long_lines = lines.strip('\n')
                with open(f + "\\" + "new_" + str(files), 'a') as new_files:                
                    new_files.write(str(long_lines) + os.linesep)
                    new_files.close()               
        print file_count, files, "line_count: ", line_count
    print
    print "Total txt file count: " , file_count
    print
long_lines()

def convert_txt_to_xls():                
    corrected_texts = glob.glob("output\*.txt")
    count=0
    for corrected in corrected_texts:
        count+=1
        xls_files = (str(corrected[:-4]) + ".xls")
        print corrected, " converted to: ", xls_files    
        arcpy.TableToExcel_tableconversion(corrected, xls_files)
    print
    print "Total xls files: ", count
convert_txt_to_xls()


def add_xls_files_to_single_Excel():
        print
        print "Step 10 ---------------------------------"
        xls_files = glob.glob("output/*.xls")
        sheet_names = []
        merged_book = xlwt.Workbook()
        [sheet_names.append(os.path.basename(v)[4:-4]) for k, v in enumerate(xls_files)]
        print "Merging the xls files as worksheets to a single Excel document."
        for k, xls_file in enumerate(xls_files):
                print xls_file , " merged to single Excel."
                book = xlrd.open_workbook(xls_file)        
                ws = merged_book.add_sheet(sheet_names[k])
                for sheetx in range(book.nsheets):                
                    sheet = book.sheet_by_index(sheetx)
                    for rx in range(sheet.nrows):                    
                        for cx in range(sheet.ncols):
                            ws.write(rx, cx, sheet.cell_value(rx, cx))
                            merged_book.save("Median_Dates.xls")
        print "Merging to a single Excel document complete."
        print
add_xls_files_to_single_Excel()

def convert_to_xlsx():
    excel = glob.glob("output/'Median_Dates.xls")
    xlsx_excel = glob.glob("output/'Median_Dates.xlsx")

    workbook_xls = xlrd.open_workbook(excel)
    workbook_xlsx = openpyxlWorkbook()
    print
    print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')


    count=0
    for worksheet in workbook_xls.sheets():
        count+=1
        number_of_rows = worksheet.nrows
        number_of_columns = worksheet.ncols
    for worksheets in workbook_xls.sheet_names():
        print "Worksheet: ", worksheets , "| number of columns: " , number_of_columns, "| number of rows: ", number_of_rows
    print "Worksheet total number: ", count
    print
    for i in xrange(0, workbook_xls.nsheets):
        count+=1
        xls_sheet = workbook_xls.sheet_by_index(i)
        sheet = workbook_xlsx.active if i == 0 else workbook_xlsx.create_sheet()
        sheet.title = xls_sheet.name
        for row in xrange(0, xls_sheet.nrows):
            for col in xrange(0, xls_sheet.ncols):
                sheet.cell(row=row + 1, column=col + 1).value = xls_sheet.cell_value(row, col)
                workbook_xlsx.save(xlsx_excel)
        print 'xls worksheet: ', sheet.title , '| now converted to xlsx and merged to final xlsx document.'
    print "Finish 
```

### Copy ESRI Grids 
```
'''
Mark Bradley
Copy_Grids.py

Purpose:
For copying grid data to same location as this script.

Output:
Can copy...
* all or any tiles
* any or all themes: forest extent, clearance and reveg
* all or any years

Creates a log file in same location as script showing what was copied, how many grids and date/time.
'''
import arcpy, sys, os, time, shutil
from datetime import datetime
from time import strftime
from arcpy import env 
arcpy.env.overwriteOutput = True


TARGET = r"P:\path" 
DESTINATION = os.getcwd()
LOG = 'Copy_Grids.txt' # Change log file name if necessary

TILES = ['sd52', 'sd53', 'se51', 'sd54' ,'se52', 
         'se53', 'se54', 'se55', 'sf55', 'sg50',
         'sg55', 'sg56', 'sh50', 'sh51', 'sh52',
         'sh53', 'sh54', 'sh55', 'sh56', 'si50',
         'si51', 'si53', 'si54', 'si55', 'si56',
         'sj54', 'sj55', 'sk55']

EPOCHS =  ['15', '14', '13', '12', '11', '10', '09', # 72 to NIR_16_14
          '08', '07', '06', '05', '04', '02', '00',
          '98', '95', '92', '91', '89','88', '85', '80', '77', '72']

THEMES = ['clear', 'forst', 'reveg']

class log_maker: # Log File section
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'w')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()    
writer = log_maker(sys.stdout, LOG) 
sys.stdout = writer


print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
print

count_all=0
for t in TILES:    
    if not os.path.exists(t):
        time.sleep(1)
        os.makedirs(t)
        print t, 'directory did not exist and now created'

        for th in THEMES:           
            count=0
            for yr in EPOCHS:                
                input_directory = TARGET + "\\" + t + "\\" + 'clear_raw'                
                raster = TARGET + "\\" + t + "\\" + 'clear_raw' + "\\" + th + yr               
                arcpy.env.workspace = input_directory
                raster_list = arcpy.ListRasters("*", "GRID")                             
                for r in raster_list:                    
                    if r == raster[26:]:
                        count_all+=1
                        count+=1
                        DEST = DESTINATION + "\\" + t
                        ins = input_directory + "\\" + r                                    
                        outs = DEST + "\\" + r                                               
                        print "Copy grid", ins, "to:", outs
                        arcpy.CopyRaster_management(ins, outs)                      
                      
            print t, th ,"grids copied:", count
print    
print "Total grids copied:", count_all, 'Process ended: ', strftime('%a, %d %b %Y %H:%M:%S')
```

### GDAL Convert ESRI Grids to GeoTiffs
```
'''
Mark Bradley
GDAL_Convert_ESRI_Grids_to_GeoTiffs.py
'''

import fnmatch, os, sys, time
sys.path.append(r"f:\gdal")
import import_modules # enables module pointing from another directory
######################
from osgeo import gdal  
from osgeo.gdalconst import *  
import numpy, struct, subprocess # despite gdal having been imported by import_modules
                                 # it still requires being stated again.
##############################
from datetime import datetime
from time import strftime
startTime = time.time()

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'w')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'GDAL_Grid_to_Tiff_time_test.txt')
sys.stdout = writer
################################
STATES = ['previous','current']
TILES  = ['se51', 'sd54', 'se54', 'sh51', 'sh52', 'sh53', 'sd52',
          'sd53', 'se55', 'sf55', 'sg50', 'sg55', 'sg56', 'sh50',
          'sh55', 'sh56', 'si50', 'si51', 'si53', 'si54', 'si55',
          'si56', 'sj54', 'sj55', 'sk55']
THEME  = ['clear\clear', 'reveg']
EPOCHS = ['12', '11', '10', '09', '08', '07', '06', '05',
          '04', '02', '00', '98', '95', '92', '91', '89']
rootPath = r"f:\gdal\gdal_work"
print 'Process started', strftime('%a, %d %b %Y %H:%M:%S')
count=0
for root, dirs, files in os.walk(rootPath):
    for filename in fnmatch.filter(files, 'w*.adf'): # fnmatch and filter to get the pattern
        count+=1
        grids = (os.path.join(root, filename))
        src_ds = gdal.Open(grids)
        clear = "clear\clear"
        reveg = "reveg"
        if clear in grids or reveg in grids:          
            grids = grids.replace('\w001001.adf','')
            grids = grids.replace('\w001001x.adf','')
            for st in STATES:
                for t in TILES:
                    for th in THEME:                        
                        for ep in EPOCHS:
                                if st in grids:
                                    if t in grids:
                                        if th in grids:
                                            if ep in grids:
                                                dst_ds = rootPath + "\\" + st + "_" + t + "_" + th + ep + ".tif"
                                                dst_ds = dst_ds.replace('clear\clear','clear')
                                                printdst_ds = dst_ds                                                
                                                format = "Gtiff" # http://www.gdal.org/frmt_various.html
                                                driver = gdal.GetDriverByName(format)
                                                dst_ds = driver.CreateCopy(dst_ds, src_ds, 0, options = ['COMPRESS=LZW']) # http://linfiniti.com/2011/05/gdal-efficiency-of-various-compression-algorithms/                                           
                                                b = os.stat(printdst_ds).st_size
                                                mb = float(b/(1000000.00))
                                                print count, 'Converted from : ', grids, " to: ", printdst_ds, ' Time: ', time.time() - startTime, 'seconds ' + "|" + ' MByte size: ' , mb
                                                dst_ds = None
                                                src_ds = None        
print 'Total: ', count, ' grids converted', strftime('%a, %d %b %Y %H:%M:%S')
```

### Grid to GeoTIFF converting script
```
# GeoTIFF converting script

# MUST BE RUN ON THE FAT CLIENT FOR Arcpy.da.Walk()

'''
Mark Bradley 
GeoTIFF_Conversion.py

Program use:
Converts to GeoTIFFs
Run this script in the location where you want to create the folders to
populate with the GeoTIFs converted from the raw data forst grids.

Script will:
- Create 28 folders for listed tiles.
- Reads through the directory and outputs to respective
 folders the converted tifs.
- Outputs a log file called CMT_Grids_to_TIFF_conversion_log.txt.

'''
log = 'CMT_Grids_to_TIFF_conversion_log.txt'

### GLOBAL CONSTANTS SECTION #####
TARGET = r"P:\path" #\archive\2014\TM\gis" 
DESTINATION = r"P:\projects\cmt\CMT_GeoTiffs" # Change destination folder here.
# Add/Remove tiles and years as necessary to procedure.

TILES = ['sd52', 'sd53', 'sd54', 'se51', 'se52', 
         'se53', 'se54', 'se55', 'sf55', 'sg50',
         'sg55', 'sg56', 'sh50', 'sh51', 'sh52',
         'sh53', 'sh54', 'sh55', 'sh56', 'si50',
         'si51', 'si53', 'si54', 'si55', 'si56',
         'sj54', 'sj55', 'sk55']


EPOCHS = ['15', '14', '13', '12', '11', '10', '09',
          '08', '07', '06', '05', '04', '02', '00',
          '98', '95', '92', '91', '89']

###################################
import os, sys, arcpy
from datetime import datetime
from time import strftime
###################################
class log_maker: # Log File section
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'w')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()    # Change log file name if necessary
writer = log_maker(sys.stdout, log) 
sys.stdout = writer
###################################

# DO NOT CHANGE ANYTHING BELOW!!

###################################
print
arcpy.env.compression = "LZ77" 
arcpy.env.pyramid = 'NONE'     
count=0
print 'Process started: ', strftime('%a, %d %b %Y %H:%M:%S')
print
try:
    for t in TILES:
        os.makedirs(t)        
        input_folders = TARGET + "\\" + t
       
        DIRS = TARGET + "\\" + t
        arcpy.env.overwriteOutput = True
        arcpy.env.workspace = DIRS
      
        walk = arcpy.da.Walk(DIRS, topdown=True, datatype="RasterDataset", type=['GRID'])   
        for dirpath, dirnames, filenames in walk:
            if dirpath == input_folders:            
                for yr in EPOCHS:
                    count+=1
                    grids = 'forst' + yr                
                    infiles = DIRS + "\\" + 'clear_raw' + "\\" + grids
                    outfiles = DESTINATION + "\\" + t + "\\" + 'forst' + yr + '.tif'
                    
                    arcpy.CopyRaster_management(infiles,outfiles,"#","#","-2147483647","NONE","NONE","#","NONE","NONE")
                    print 'From: ', infiles, ' to ', outfiles, ' Conversion complete: ', strftime('%H:%M:%S')
    print                
    print 'Total: ', count, ' tif files converted from ', count, ' grids.' , strftime('%a, %d %b %Y %H:%M:%S')
    print
except:
    print 'Check you given a correct destination - because the target directory will never change.'
    print 'Or delete the created folders and re-run the script.'
```

### Zonal Statistics
```
'''
Mark Bradley
Zonal_Statistics.py
'''
import arcpy, os, sys
from arcpy import env
from time import strftime

site = r"F:\exported" 
arcpy.env.workspace = site

class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'Area_Log.txt')
sys.stdout = writer

fcList = arcpy.ListFeatureClasses()
for shp in fcList:
     print "list of all shapefiles :" , shp

unions = ["tiles_1990_union.shp","tiles_1991_union.shp", "tiles_1992_union.shp","tiles_1993_union.shp",
          "tiles_1994_union.shp","tiles_1995_union.shp","tiles_1996_union.shp","tiles_1997_union.shp",
          "tiles_2001_union.shp","tiles_2002_union.shp", "tiles_2003_union.shp", "tiles_2004_union.shp",
          "tiles_2005_union.shp", "tiles_2006_union.shp", "tiles_2007_union.shp", "tiles_2008_union.shp",
          "tiles_2009_union.shp", "tiles_2010_union.shp","tiles_2011_union.shp","tiles_2012_union.shp",
          "tiles_2013_union.shp"]
print
print '###########################################################'

arcpy.env.overwriteOutput = True


count = 0
for union in unions:
    count+=1
    # a) Create output folder
    statoutput_folder = site + "\\" + "all_years_sum_tentype_burnt_tiles"
    if not os.path.exists(statoutput_folder):
        os.makedirs(statoutput_folder)
        print
        print statoutput_folder, ' :folder created to put the stats in.'
        print
        print '###########################################################'
    
    arcpy.env.workspace = statoutput_folder
    
    arcpy.MakeFeatureLayer_management (site + "\\" + union, "union_layer")  
    sql = '"Ten_Type" <> 0 AND "MTH_ID" <> 0'        
    arcpy.SelectLayerByAttribute_management("union_layer", "NEW_SELECTION", sql)

    statsfield = [["Area", "SUM"]]
    case_field = ["Ten_Type", "MAP_ID", "YEAR"]

    arcpy.Statistics_analysis("union_layer", statoutput_folder + "\\" + union[:-4] + "_sum_area_ten_type_burnt_tiles" + ".dbf", statsfield, case_field)
    print count, union, 'dbf output created' , strftime('%a, %d %b %Y %H:%M:%S')   
```

### GDAL Multiple CPU 
```
'''
Mark Bradley
GDAL_Compare_Change.py

Purpose:
Enables using all the CPU's on a server to read the archive raw theme and this year's themes as arrays, to output text file data on the discrepancies between the datasets.

The output tables have the following naming conventions:

CPN_TABLE_%tile%_%theme%.txt

Example:
CPN_TABLE_sd52_clear.txt

Within this text file will be 5 columns of data with a space between each column.
%tile%_%theme%epoch% ones twos seconds count

Example:
sd52_clear12 702511 832882 125 1

* The ones are the equivalent to the CPN_IN of the past AML

* The twos are the equivalent to the CPN_OUT of the past AML

* The seconds are the cumulative time it took to complete each pair of calculations. 

* The count is the number paired calculations in each theme of the tile.
  - the purpose of the count is if one expects 21 epochs then 21 is the total count number one must see.


How to use this program:

1.) Place this script into a folder.
2.) Hold SHIFT key down and press right button on mouse.
3.) Open CMD in folder i.e. "Open command window here".
4.) Input the following to the CMD: script, output directory, theme and tile.

Follow this example:

At the prompt type: C

Then put in a space after the script name and copy in the directoy of where you put the script.
Don't forget to preface the directory name with the server.

CPN_READ_GRIDS_CLUSTER_part1.py \\path

Then type in the theme, which is 'reveg', or 'clear' or 'both' (without the inverted commas) and the tile name.

Example:
reveg sd52

The full example input would look like this:

CPN_READ_GRIDS_CLUSTER_part1.py \\path both sk55

Note: you can't put in a tile name that does not exist in the two input dataset directories. 

Note: add new epochs to the epoch list as we advance into the future. This year's inventory will require a '13' added to the list.

'''

import os, sys, time
sys.path.append(r"\\path")
import import_modules 
######################
from osgeo import gdal, ogr
from osgeo.gdalconst import *
from osgeo.gdalnumeric import *
import numpy, struct, subprocess
import numpy as np
from gdal_calculate import Dataset, Env
from datetime import datetime
from time import strftime
startTime = time.time()
from time import strftime

def cpn_process(TILES, THEME, cpn_output_folder):
    EPOCHS = ['13', '12', '11', '10', '09', '08', '07', '06', '05', '04', '02', '00', '98', '95', '92', '91', '89', '88', '85', '80', '77','72'] # add epochs as required.
    print 'Started: ' , strftime('%a, %d %b %Y %H:%M:%S')
    count = 0
    for t in TILES:
        for th in THEME:
            print t + " :  " + th
            if not os.path.isfile(cpn_output_folder + "\\CPN_TABLE_" + t + "_" + th + ".txt"):
                for ep in EPOCHS:
                    count+=1
                    a = Dataset(r"\\path" + "\\gis\\" + "\\" + t + "\\" + "clear_raw" + "\\" + th + ep)            
                    b = Dataset(r"\\path" + "\\gis\\archive\\gis" + "\\" + t + "\\" + "clear_raw" + "\\" + th + ep)           
                    grid = (a > b) + ((a < b) * 2)
                    counts = np.array(grid.GetRasterBand(1).ReadAsArray())
                    ones = np.count_nonzero(counts == 1)
                    twos = np.count_nonzero(counts > 1)
                    print count, t + "_" + th + ep , ' ones: ', ones, ' twos: ', twos, 'Seconds: ', time.time() - startTime
                    text_file = open(cpn_output_folder + "\\CPN_TABLE_" + t + "_" + th + ".txt", "a")
                    text_file.write(t + "_" + th + ep +(' %i %i %i %i\n' % (ones, twos, time.time() - startTime, count)))
                    text_file.close()                    
                    counts = None                
            else:
                print str(cpn_output_folder + "\\CPN_TABLE_" + t + "_" + th + ".txt")  + " already exists"
    print 'Completed: ' , strftime('%a, %d %b %Y %H:%M:%S')

if __name__ == '__main__':

    # This section required for running from command line

    arglist = sys.argv[1:]
    outputdirectory = arglist[0]
    maptheme = arglist[1]
    if maptheme == "both" or maptheme == "BOTH":
        maptheme = ['clear', 'reveg']
    elif maptheme == "clear":
        maptheme = ['clear']
    elif maptheme == "reveg":
        maptheme = ['reveg']
    else:
        print "theme not recognised, I am about to crash - please ensure option of 'both', 'clear' or 'reveg' used."
    maptile = arglist[2:]

    print "sys argvs are :" + str(sys.argv[1:])
    print maptile
    print outputdirectory

##    # This section Required for running from IDLE
##
##    #maptile = ['sd52', 'sd53', 'se51', 'sd54', 'se54', 'sh51', 'sh52', 'sh53', 'sd52', 'sd53', 'se55', 'sf55', 'sg50', 'sg55', 'sg56', 'sh50', 'sh55', 'sh56', 'si50', 'si51', 'si53', 'si54', 'si55', 'si56', 'sj54', 'sj55', 'sk55']
##    maptile = ['sd52']
##    maptheme  = ['clear', 'reveg']
##    outputdirectory = r"\\path\GDAL_work\Compare"


    # This is required for both.

    cpn_process(maptile,maptheme,outputdirectory)
```

### Move From List
```
'''
'''
Mark Bradley
Copy_from_List.py

Program use:
Recursively copies files from a directory of one or many folders to a single target folder
from a text list. First create the file text list then run the script in same folder.
'''

import os, os.path, shutil, sys, time
from datetime import datetime
from time import strftime


SOURCE = os.getcwd()                            # cwd is the current working directory
TEXT_LIST = 'file_name_list.txt'                # this is the text list of files
SOURCE_LIST = SOURCE + "\\" + TEXT_LIST
DESTINATION = SOURCE + "\\" + "DESTINATION"     # destination folder created where the copied files go
MOVE_LOG = SOURCE + '\\' + 'move_log.txt'       # log of process to source folder

   
if os.path.exists(SOURCE_LIST):

    try:
        class log_maker:
            def __init__(self, stdout, filename):
                self.stdout = stdout
                self.logfile = file(filename, 'a')
            def write(self, text):
                self.stdout.write(text)
                self.logfile.write(text)
            def close(self):
                self.stdout.close()
                self.logfile.close()
        writer = log_maker(sys.stdout, MOVE_LOG) 
        sys.stdout = writer

        print 'This will copy your files listed in: ', TEXT_LIST , 'to: ' , DESTINATION 
        print

        if os.path.exists(DESTINATION):
            shutil.rmtree(DESTINATION)
            print 'Directory: ' , DESTINATION, 'deleted'
        if not os.path.exists(DESTINATION):
            time.sleep(3)
            os.makedirs(DESTINATION)
            print 'Directory: ', DESTINATION, 'created'
            print


        print '******************************************************************'
        print
        print 'Source directory: ', SOURCE
        print
        print 'Destination directory: ', DESTINATION
        print
        print '******************************************************************'
        print
        print "Files in text file list to be copied to", DESTINATION
        print 'Starting time: ' , strftime('%a, %d %b %Y %H:%M:%S')
        print

        def the_list():
                with open (TEXT_LIST,'r') as list_of_files:
                     count=0
                     list=[]
                     for lines in list_of_files:
                         list.sort()
                         count+=1
                         clean_lines = lines.rstrip('\n')
                         print count, clean_lines
                print
                print 'Total count of listed files to be copied: ', count

        the_list()
        find_files=[]
        with open(TEXT_LIST) as list_of_files:
            for row in list_of_files:
                find_files.append(row.strip())
        print '******************************************************************'
        print
        for root, dirs, files in os.walk(SOURCE):
            for f in files:
                if f in find_files:                            
                    shutil.copy(os.path.abspath(root + '/' + f),DESTINATION)
                    
        print            
        print '******************************************************************'
        print
        the_list()

    except:
        print "File copying process completed."
        print
      

    def check():
        print "Check of files copied..."
        for root, dirs, files in os.walk(DESTINATION):
            count=0
            list=[]
            for f in files:
                list.sort()
                count+=1
              
                try:
                    with open (TEXT_LIST,'r') as list_of_files:
                        count1=0
                        for lines in list_of_files:
                            list.sort()
                            count1+=1
                            clean_lines = lines.rstrip('\n')
                            if str(clean_lines) == str(f):
                                print "Order of match; file from list:", count1, clean_lines, \
                                      '\t', '\t', "matches copied file: ", DESTINATION + '\\' + f                                      
                               
                except:
                    print count, "File list does not match files copied."
            print
            print "Total: ", count, "files verified and QA met."
            print "Process complete" , strftime('%a, %d %b %Y %H:%M:%S')
        
    check()
else:
    print
    print "FAIL: you are missing the file_name_list.txt, so get that then run this script!"
    print

```

### Convert Julian Dated Landsat Images to Regular Dates
```
Mark Bradley
JulianDates.py

import datetime
from glob import glob
from os import rename
import os, sys, shutil
from time import strftime
class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'JulianDate_to_RegularDate.txt')
sys.stdout = writer
for fname in glob('*.jpg'):
    day = int(fname[13:-9])
    date = datetime.datetime(2013, 1, 1) + datetime.timedelta(day-1)
    newFilename = 'LC8_%s.jpg'%date.strftime('%d%m%Y')
    rename(fname, newFilename[:])
    print fname , 'now changed to' , newFilename 
```

### Conditional Probability Tables
```
'''
Mark Bradley 
CPN_tables.py

Program purpose:
* Ends the need for manual data entry to Excel from the tables generated to compare CPN change.
* First run READ_GRIDS_Cluster.py

Program features:
* Creates a single Excel document with each CPN compare text file processed into a tile named worksheet.
* Each time the script is run a new final output Excel document is created. This will ensure the latest version Excel
  reflects the latest input text table data. We only want one (1) version of Excel document!
* Will not damage, delete or corrupt the CPN text table data.

Program use:
* Will run in any folder provided at least one CPN_TABLE_%tile%_%theme%.txt file accompanies this script.
* Will create a folder called dbf_folder to process the data in if it does not exist.
* If the dbf_folder exists it will be deleted and a new dbf_folder will be created to process the data in.
  - this ensures a clean and latest Excel document every time the script is run!
  - I have set a 3 second delay on writing the new folder so you can see the deletion and re-creation.

Directions:
- Follow the numbers in the script as each self-explanatory routine will correlate to the steps given below.
- Note: I have made a verbose print out to the shell which reflects each step. Read the shell.

# 1.a) If directory folder dbf_convert exists it will be deleted
# 1.b) Creates a new directory folder of dbf_convert

# 2.) Converts all input text files to dbf files.
# 3.) Adds fields and populates them into all dbf files.
# 4.) Possible duplicates are removed so each tuple is a unique entry.
# 5.) The required math of the tables is calculated i.e. the minus: (in - out); and the percent change:(in - out / (in) + (out)) 
# 6.) Each pair of tiles' tables -- clear and reveg -- are joined to the one table of CPN_TABLE_%tile%_clear_txt.dbf.
# 7.) Because the reveg tables are now joined to the clear tables the obsolete reveg dbf tables  and reveg xml files are deleted.
# 8.) Unwanted fields are deleted to create clean tables.
# 9.) dbf tables are converted to xls files.
# 10.) xls files are merged to a single Excel and conveniently located where this script is run.
'''

from __future__ import absolute_import
try:
    from cStringIO import StringIO
except ImportError:
    from StringIO import StringIO
import xlrd
def workbook_to_reader(xlwt_wb):
    """
        convert xlwt Workbook instance to an xlrd instance for reading
    """
    fh = StringIO()
    xlwt_wb.save(fh)
    # prep for reading
    fh.seek(0)
    return xlrd.open_workbook(file_contents=fh.read())
import sys
sys.path.append(r"C:\Python279\Lib\site-packages\xlwt")
import xlwt
import arcpy, glob, shutil, time, xlrd, xlwt, os, os.path
from arcpy import env
from datetime import datetime
from time import strftime
arcpy.env.overwriteOutput = True

print
print "Start time: ", strftime('%a, %d %b %Y %H:%M:%S')
print
print "Relax"
print "The Excel document will be here for you!"
print "--------------------------------------------"
print
# 1.a
if os.path.exists('dbf_convert'):
    print "Step 1 ---------------------------------"
    print "Folder -- dbf_convert -- exists and will now be deleted!"
    shutil.rmtree('dbf_convert')
# 1.b
if not os.path.exists('dbf_convert'):
    time.sleep(3)
    os.makedirs('dbf_convert')
    print "Three second delay: folder -- dbf_convert -- now created."
    dbf_convert = 'dbf_convert'
# 2
try:
    def Convert_txt_to_dbf():
        extension = "txt"
        print
        print "Step 2 ---------------------------------"
        print "Text file/s now being read."
        for input_text_file in (f for f in os.listdir(".") if f.endswith(extension)):
            output_dbf_file = "CPN_TABLE.dbf"
            arcpy.TableToDBASE_conversion(input_text_file, dbf_convert)
        print "Text file/s now converted to dbf"        
    Convert_txt_to_dbf()
except:
    print "Oh no, it crashed at the convert the text to dbf stage!"
# 3
try:
    def AddPopulateFields():
        env.workspace = dbf_convert
        print
        print "Step 3 ---------------------------------"
        print 'Adding and populating tables.'
        extension = "dbf"
    #____________________________    
        field_name1 = "TILE"
        field_name2 = "UNIQUE"
        field_name3 = "YEAR"    
        field_name4 = "CPN_OUT"
        field_name5 = "CPN_IN"
        field_name6 = "IN_OUT"
        field_name7 = "PerChange"
        field_name8 = "________"
    #____________________________  
        for feature_class in (f for f in os.listdir(dbf_convert) if f.endswith(extension) ):
            print feature_class            
    #________________________________________________________________________________________      
            arcpy.AddField_management(feature_class,field_name1,"Text","20","20","","","NULLABLE","NON_REQUIRED","")
            arcpy.AddField_management(feature_class,field_name2,"Text","20","20","","","NULLABLE","NON_REQUIRED","")
            arcpy.AddField_management(feature_class,field_name3,"SHORT")
            arcpy.AddField_management(feature_class,field_name4,"LONG")
            arcpy.AddField_management(feature_class,field_name5,"LONG")
            arcpy.AddField_management(feature_class,field_name6,"LONG")
            arcpy.AddField_management(feature_class,field_name7,"FLOAT")
            arcpy.AddField_management(feature_class,field_name8,"Text","20","20","","","NULLABLE","NON_REQUIRED","")
            print "Fields now added."            
    #________________________________________________________________________________________ 
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                if ((len(row.Field1))== 12):
                    row.TILE = (row.Field1[:-8])
                    cur.updateRow(row)            
            del row
        del cur
        print 'Tile field populated'       
    #________________________________________________________________________________________
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                if ((len(row.Field1))== 12):
                    row.UNIQUE = (row.Field1[:-2])
                    cur.updateRow(row)            
            del row
        del cur
        print 'Year field populated'
    #________________________________________________________________________________________        
        
        print 'Unique field populated'
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                if ((len(row.Field1))== 12):
                    row.YEAR = (row.Field1[10:])
                    cur.updateRow(row)            
            del row
        del cur
        print 'Unique field populated'
   #________________________________________________________________________________________
        
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                if row.YEAR <= 72  or row.YEAR <= 98:
                    row.YEAR = row.YEAR + 1900
                    cur.updateRow(row)            
            del row
        del cur
        print '1900 years processed'
        
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                if row.YEAR == 1900 or row.YEAR <= 1970:
                    row.YEAR = (row.YEAR + 2100) - 2000
                    cur.updateRow(row)            
            del row
        del cur
        print '2000 years processed'
    #________________________________________________________________________________________ 
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:        
                row.CPN_OUT = (row.Field3)
                cur.updateRow(row)            
            del row
        del cur
        print 'CPN Out field populated'        
    #________________________________________________________________________________________ 
        for feature in (f for f in os.listdir(dbf_convert) if f.endswith(extension)):
            cur = arcpy.UpdateCursor(feature)
            for row in cur:        
                row.CPN_IN = (row.Field2)
                cur.updateRow(row)            
            del row
        del cur
        print 'CPN IN field populated'        
    AddPopulateFields()
except:
    print "Oh no, it crashed at the create fields and populate them stage!"
# 4
try:
    def RemoveDuplicates():
        print
        print "Step 4 ---------------------------------"
        print 'Deleting any duplicates to ensure clear tabulated data.'
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            arcpy.DeleteIdentical_management(feature, "Field1", "", "0")
        print 'Completed deleting duplicates to ensure clear tabulated data.'
    print
    RemoveDuplicates()
except:
    print "Oh no, it crashed at the stage of removing possible duplicates!"
# 5
try:
    def CalculateMinus_andPercentChange():
        print
        print "Step 5 ---------------------------------"
        print 'Calculating the math into the tables.'
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            cur = arcpy.UpdateCursor(feature)
            for row in cur:
                row.IN_OUT = (row.CPN_IN)- (row.CPN_OUT)
                cur.updateRow(row)
            del row
        del cur
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            arcpy.CalculateField_management(feature, "PerChange", "[IN_OUT] /( [CPN_IN] + [CPN_OUT])", "VB", "")
        print 'Calculated the math into the tables.'
    CalculateMinus_andPercentChange()
except:
    print "Oh no, it crashed at the Calculate Minus and Percent Change math calculations stage!"    
# 6
try:
    def TableJoin():
        print
        print "Step 6 ---------------------------------"
        print 'Table join work will start.'
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            trimmed = feature[:-19]
            tile = feature[22:-14]
            theme = feature[27:-8]
            if theme == "clear":
                clear_theme = theme
            if theme == "reveg":
                reveg_theme = theme
                clear_table = trimmed + "_" + tile + "_" + clear_theme + "_txt" + ".dbf"
                reveg_table = trimmed + "_" + tile + "_" + reveg_theme + "_txt" + ".dbf"
                print "Table join on pairs: " , clear_table, "" , reveg_table
                arcpy.JoinField_management(clear_table, "OID", reveg_table, "OID", "")
        print "Table joins complete."                
    TableJoin()
except:
    print "Oh no, the Table Joined stage crashed!"
# 7  
try:
    def DeleteUnwantedRevegTables():
        features = glob.glob("dbf_convert/*reveg_txt.dbf")
        print
        print "Step 7 ---------------------------------"
        print 'Unnecessary reveg dbf and reveg xml files wil be deleted.'
        for reveg_dbf in features:
            os.remove(reveg_dbf)
            features = glob.glob("dbf_convert/*reveg_txt.dbf.xml")
        for reveg_xml in features:
            os.remove(reveg_xml)
        print 'Unnecessary reveg dbf and xml files have been deleted.'
    DeleteUnwantedRevegTables()    
except:
    print "Oh no, the delete unwanted reveg tables stage failed!"
# 8
try:
    def DeleteUnwantedFields():
        print
        print "Step 8 ---------------------------------"
        print "Deleting fields process. Be patient."
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            keep_list = ["OID", "TILE", "UNIQUE", "YEAR", "CPN_OUT", "CPN_IN", "IN_OUT", "PerChange", "________", "UNIQUE_1", "YEAR_1", "CPN_OUT_1", "CPN_IN_1", "IN_OUT_1", "PerChang_1"]
            fields = arcpy.ListFields(feature)
            for field in fields:
                if field.name not in keep_list:
                    print "Deleted unwanted field name:", feature, field.name
                    arcpy.DeleteField_management(feature, field.name)
    print 'Unwanted fields now deleted.'                
    DeleteUnwantedFields()    
except:    
    print 'Oh no, the delete unwanted fields stage has crashed!'
# 9
try:
    def Convert_dbf_to_Excel():
        arcpy.ImportToolbox("L:/software/arcgis/TOOLS/Excel_and_CSV_Conversion_Tools/ExcelTools/Excel and CSV Conversion Tools.tbx")
        print
        print "Step 9 ---------------------------------"
        features = glob.glob("dbf_convert/*.dbf")
        for feature in features:
            print feature
            CPN_TABLE_txt_dbf = feature
            CPN_TABLE_txt_xls = feature[:-4] + ".xls"
            arcpy.TableToExcel_tableconversion(CPN_TABLE_txt_dbf, CPN_TABLE_txt_xls)
            print "Converting complete."
    Convert_dbf_to_Excel()
except:    
    print 'Oh no, the convert dbf to Excel stage has crashed!'
    

# 10
try:   
    def add_xls_files_to_single_Excel():
            print
            print "Step 10 ---------------------------------"
            xls_files = glob.glob("dbf_convert/*.xls")
            sheet_names = []
            merged_book = xlwt.Workbook()
            [sheet_names.append(os.path.basename(v)[10:-14]) for k, v in enumerate(xls_files)]
            print "Merging the xls files as worksheets to a single Excel document."
            for k, xls_file in enumerate(xls_files):
                    print xls_file , " merged to single Excel."
                    book = xlrd.open_workbook(xls_file)        
                    ws = merged_book.add_sheet(sheet_names[k])
                    for sheetx in range(book.nsheets):                
                        sheet = book.sheet_by_index(sheetx)
                        for rx in range(sheet.nrows):                    
                            for cx in range(sheet.ncols):
                                ws.write(rx, cx, sheet.cell_value(rx, cx))
                                merged_book.save("CPN_Compare_Change_Excel.xls")
            print "Merging to a single Excel document complete."
    add_xls_files_to_single_Excel()
    print
    print "Complete: ", strftime('%a, %d %b %Y %H:%M:%S')
    print
except:
    print "Oh no, adding all the xls files as worksheets to a single Excel has failed!"
```

### Datebounds DBF editing
```
'''
Datebounds attribute table editing template.
Mark Bradley
Full_Datebounds.py

Program use:
Loops through a folder targeting all dbf files.

1.) Creates a text log output of all processing.
2.) Deletes all dbf table fields except first two fields.
3.) Adds wanted fields to all dbf tables.
4.) Populates rows on a file name called 'field name' with respective
    file name.
5.) Creates a series of short integer number dummy fields to enable
    date fields for Primary and Fill in date format.
6.) Deletes the series of contruction dummy fields.
7.) Converts the processed dbf files to csv files.


Program can be broken up to individual programs on each
red hashed routine block if accompanied with the import modules.
Prudent too to accompany individual programs with the log script.
'''
##############################################################
import os, sys, arcpy, arcgisscripting # import modules
gp = arcgisscripting.create(10.1)
from datetime import datetime
from time import strftime
print
################################################################
# Routine 1: CREATE LOG FILE ###################################
# Creates a log output of all processes as datebounds_log.txt in
# same folder as the processed dbf files.
################################################################
print
print 'Patience needed, so please wait...'
print
print
class log_maker:
    def __init__(self, stdout, filename):
        self.stdout = stdout
        self.logfile = file(filename, 'a')
    def write(self, text):
        self.stdout.write(text)
        self.logfile.write(text)
    def close(self):
        self.stdout.close()
        self.logfile.close()
writer = log_maker(sys.stdout, 'datebounds_log.txt')
sys.stdout = writer
print 'Routine 1: CREATE LOG FILE ###################################'
print 'Creates a log output of all processes as datebounds_log.txt in '
print 'same folder as the processed dbf files.'
###############################################################
# Routine 2: DELETE UNWANTED FIELDS ###########################
###############################################################
print
print '# Routine 2: DELETE UNWANTED FIELDS ####################'
print strftime('%a, %d %b %Y %H:%M:%S')
gp.toolbox = "management"
count = 0
extension = "dbf"
list = []
        # loops through dbf files in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):
    print
    count +=1
    list.sort()
    print
    print '##################', feature_class, 'being processed!'
    keep_list = ['OID', 'Field1'] 
    item = feature_class
    fields = gp.ListFields(item)
    list = []
    for field in fields:
        if field.Name not in keep_list:
            list.sort()
            gp.deletefield(item, field.Name)
            print 'The field', field.Name + " is deleted"
print count, "unwanted fields in the dbf files were deleted ", strftime('%a, %d %b %Y %H:%M:%S')
print
##########################################################
# Routine 3: ADD WANTED FIELDS  ##########################
##########################################################
print '# Routine 3: ADD WANTED FIELDS  ###################'
print
print 'Adding field names to the dbf tables...'
print
extension = "dbf"      
count = 0
list = []
field_name1 = "path"
field_name2 = "row"
field_name3 = "primary"     
field_name4 = "fill"
field_name5 = "PR_1num"
field_name6 = "PR_2num"
field_name7 = "PR_3num"  
field_name8 = "Fill_1num"
field_name9 = "Fill_2num"        
field_name10 = "Fill_3num"
        # loops through dbfs in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):
    list.sort()
    arcpy.AddField_management(feature_class,field_name1,"Text","20","20","","","NULLABLE","NON_REQUIRED","")
    arcpy.AddField_management(feature_class,field_name2,"Text", "20","20","","","NULLABLE","NON_REQUIRED","")
    arcpy.AddField_management(feature_class,field_name3,"Text", "20","20","","","NULLABLE","NON_REQUIRED","")
    arcpy.AddField_management(feature_class,field_name4,"Text", "20","20","","","NULLABLE","NON_REQUIRED","")
    arcpy.AddField_management(feature_class,field_name5,"SHORT")
    arcpy.AddField_management(feature_class,field_name6,"SHORT")
    arcpy.AddField_management(feature_class,field_name7,"SHORT")    
    arcpy.AddField_management(feature_class,field_name8,"SHORT")
    arcpy.AddField_management(feature_class,field_name9,"SHORT")
    arcpy.AddField_management(feature_class,field_name10,"SHORT")
    
    print 'Field names: ', field_name1, field_name2, field_name3, field_name4, field_name5, field_name6, field_name7, field_name8, field_name9, field_name10
    print " ...now appending to this dbf!"
    count += 1
    print feature_class, 'processed!'
    print '########', count, "dbf files processed ", strftime('%a, %d %b %Y %H:%M:%S') 
print
#############################################################################
# Routine 4: ADD FILE NAME TO TABLES AND TRIM IT TO TILE NAME ##########
#############################################################################
print '# Routine 4: ADD FILE NAME TO TABLES AND TRIM IT TO TILE NAME ####'
print 'Adding the file name as field TileName to the dbf...'
print
extension = "dbf"      
count = 0
list = []
        # loops through dbf files in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):
                # Process: Add Field
                list.sort()
                arcpy.AddField_management("" + feature_class, "tile_name", "TEXT", "10", "", "", "", "NON_NULLABLE", "NON_REQUIRED", "")
                # Process: Calculate Field
                arcpy.CalculateField_management("" + feature_class, "tile_name", "feature_class[11:-17]" , "PYTHON", "")
                count += 1
                print 'Appending respective tile name field to dbf table:',(feature_class[11:-17])
print count, "dbf files processed ", strftime('%a, %d %b %Y %H:%M:%S')
print
##########################################################################
# ROUTINE 5: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ############
# Sub-routine: Path ######################################################
##########################################################################
print
print '# ROUTINE 5: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #####'
print '# Sub-routine 5 - Path ############################################'
print
print 'Making the two character Path from a 27 character length line!'
print
extension = "dbf" 
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 27):
            row.Path = (row.Field1[8:-16])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ', strftime('%a, %d %b %Y %H:%M:%S') 
    del row
del cur
print
##########################################################################
# ROUTINE 6: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ############
# Sub-routine: Path ######################################################
##########################################################################
print
print '# ROUTINE 6: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #####'
print '# Sub-routine 6 - Path   ##########################################'
print
print 'Making the two character Path from a 20 character length line!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 20):
            row.Path = (row.Field1[8:-9])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ', strftime('%a, %d %b %Y %H:%M:%S')
            del row
    del cur
print
##########################################################################
# ROUTINE 7: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ############
# Sub-routine: ROW #######################################################
##########################################################################
print
print '# ROUTINE 7: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #####'
print '# Sub-routine 7 - ROW    ##########################################'
print
print 'Making the three character Row from a 27 character length line!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 27):
            row.Row = (row.Field1[11:-14])
            cur.updateRow(row)
            print feature, 'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S')
            del row
    del cur
print
############################################################################
# ROUTINE 8: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ##############
# Sub-routine: ROW #########################################################
############################################################################
print '# ROUTINE 8: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #######'
print '# Sub-routine 8 - ROW   #############################################'
print
print 'Making the two or three character Row from a 20 character length line!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 20):
            row.Row = (row.Field1[11:-7])
        cur.updateRow(row)
        print feature, 'row', count, ' processed ', strftime('%a, %d %b %Y %H:%M:%S') 
        del row
    del cur
print
##########################################################################
# ROUTINE 9: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ############
# Sub-routine: PRIMARY ###################################################
##########################################################################
print
print '# ROUTINE 9: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #####'
print '# Sub-routine 9 - PRIMARY   #######################################'
print
print 'Making the six character Primary from a 27 character length line!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 27):
            row.Primary = (row.Field1[14:-7])
            cur.updateRow(row)
        print feature, 'row', count, ' processed', strftime('%a, %d %b %Y %H:%M:%S') 
        del row
    del cur
print
###########################################################################
# ROUTINE 10: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ############
# Sub-routine: PRIMARY ####################################################
###########################################################################
print
print '# ROUTINE 10 POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #####'
print '# Sub-routine 10 - PRIMARY  #######################################'
print
print 'Making the six character Primary from a 20 character length line!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 20):
            row.Primary = (row.Field1[14:])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ', strftime('%a, %d %b %Y %H:%M:%S')
            del row
    del cur
print
############################################################################
# ROUTINE 11: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #############
# Sub-routine: FILL ########################################################
############################################################################
print '# ROUTINE 11 POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ######'
print '# Sub-routine 11 - FILL  ###########################################'
print
print 'Making the six character Fill from a 27 character length line!'
print
count = 0
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 27):
            row.Fill = (row.Field1[21:])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S') 
        del row
    del cur
print
#############################################################################
# ROUTINE 12: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES ##############
# Sub-routine: FILL  ########################################################
#############################################################################
print
print '# ROUTINE 12: POPULATE THE FIELD NAMES WITH CORRECT ATTRIBUTES #######'
print '# Sub-routine 11 - FILL   ############################################'
print
print "Making the six character Fill from a 20 character length line!"
print "Nothing to populate as there's no fill date in 20 characters."
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Field1)) == 20):
            row.Fill = (row.Field1[14:-20])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
##########################################################################
# ROUTINE 13: CREATE DUMMY COLUMNS #######################################
# Sub-routine: PRIMARY ###################################################
##########################################################################
print
print 'ROUTINE 13: CREATE DUMMY COLUMNS ##################################'
print
print 'Making the first string PR_num1!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        row.PR_1num = (row.Primary[:-4])
        cur.updateRow(row)
        print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
##########################################################################
# ROUTINE 14: CREATE DUMMY COLUMNS #######################################
# Sub-routine: PRIMARY ###################################################
##########################################################################
print
print 'ROUTINE 14: CREATE DUMMY COLUMNS ##################################'
print
print 'Making the second string PR_num2!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        row.PR_2num = (row.Primary[2:-2])
        cur.updateRow(row)
        print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
##########################################################################
# ROUTINE 15: CREATE DUMMY COLUMNS #######################################
# Sub-routine: PRIMARY ###################################################
##########################################################################
print
print 'ROUTINE 15: CREATE DUMMY COLUMNS ##################################'
print
print 'Making the third string PR_num3!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        row.PR_3num = (row.Primary[4:])
        cur.updateRow(row)
        print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
#########################################################################
#ROUTINE 16: CREATE DUMMY COLUMNS #######################################
#Sub-routine: FILL    ###################################################
#########################################################################
print
print 'ROUTINE 16: CREATE DUMMY COLUMNS #################################'
print
print 'Making the first string Fill_num1!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Fill) >= 5)):
             row.Fill_1num = (row.Fill[:-4])
             cur.updateRow(row)
             print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
#########################################################################
#ROUTINE 17: CREATE DUMMY COLUMNS #######################################
#Sub-routine: FILL    ###################################################
#########################################################################
print
print 'ROUTINE 17: CREATE DUMMY COLUMNS #################################'
print
print 'Making the second string Fill_num2!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Fill) >= 5)):
             row.Fill_2num = (row.Fill[2:-2])
             cur.updateRow(row)
             print feature, 'row', count, ' processed ', strftime('%a, %d %b %Y %H:%M:%S')
        del row
    del cur
print
#########################################################################
#ROUTINE 18: CREATE DUMMY COLUMNS #######################################
# Sub-routine: FILL   ###################################################
#########################################################################
print
print '#ROUTINE 18: CREATE DUMMY COLUMNS ###############################'
print
print 'Making the third string Fill_num3!'
print
count = 0
list = []
for feature in (f for f in os.listdir(".") if f.endswith(extension)):
    cur = arcpy.UpdateCursor(feature)
    list.sort()
    for row in cur:
        count += 1
        if ((len(row.Fill) >= 5)):
            row.Fill_3num = (row.Fill[4:])
            cur.updateRow(row)
            print feature, 'row', count, ' processed ',strftime('%a, %d %b %Y %H:%M:%S')
        del row 
    del cur
print
##########################################################################
#ROUTINE 19: CREATE PRIMARY DATE FIELD IN DATE FORMAT ####################
##########################################################################
print
##########################################################################
import os, sys # Needs the import modules to enable date format in
import arcpy   # routine 19 and 20 to work.
from datetime import datetime
import os, sys, arcpy, arcgisscripting 
gp = arcgisscripting.create(10.1)
##########################################################################
print '# ROUTINE 19: CREATE PRIMARY DATE FIELD IN DATE FORMAT ############'
print '###################################################################'
extension = "dbf"      
count = 0
list = []
        # loops through dbf files in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):    
    arcpy.env.overwriteOutput = True
    list.sort()
    arcpy.AddField_management("" + feature_class, "prim_date","DATE")
    count += 1
    print "Table", count, feature_class, 'field added!'
    rows = arcpy.UpdateCursor(feature_class)
    for row in rows:
        date_parts1 = datetime(row.getValue("pr_3num"), row.getValue("pr_2num"), row.getValue("pr_1num"))
        row.prim_date = date_parts1
        rows.updateRow(row)
    del row
del rows
print
###########################################################################
#ROUTINE 20: CREATE FILL DATE FIELD IN DATE FORMAT ########################
###########################################################################
print '# ROUTINE 20: CREATE FILL DATE FIELD IN DATE FORMAT ################'
print '####################################################################'
extension = "dbf"      
count = 0
list = []
        # loops through dbf files in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):
    arcpy.env.overwriteOutput = True
    list.sort()
    arcpy.AddField_management("" + feature_class, "fill_date","DATE")
    count += 1
    print "Table", count, feature_class, 'field added!'
    rows = arcpy.UpdateCursor(feature_class)
    for row in rows:
        if row.fill_3num >= 1 and row.fill_2num >= 1 and row.fill_1num >= 1:
            date_parts2 = datetime(row.getValue("fill_3num"), row.getValue("fill_2num"), row.getValue("fill_1num"))
            row.fill_date = date_parts2
            rows.updateRow(row)
    del row
del rows
print
#######################################################################
# Routine 21: CLEANUP: DELETE UNWANTED FIELDS #########################
#######################################################################
print '# Routine 21: CLEANUP: DELETE UNWANTED FIELDS ##################'
gp.toolbox = "management"
count = 0
extension = "dbf"
list = []
        # loops through dbf files in folder...
for feature_class in (f for f in os.listdir(".") if f.endswith(extension) ):
    count +=1
    list.sort()
    print
    print feature_class, 'being processed ',strftime('%a, %d %b %Y %H:%M:%S')
    keep_list = ['OID','Field1','path','row','primary','fill','tile_name', 'prim_date', 'fill_date'] 
    item = feature_class
    fields = gp.ListFields(item)
    list = []
    for field in fields:
        if field.Name not in keep_list:
            list.sort()
            gp.deletefield(item, field.Name)
            print 'The field ', field.Name + " is deleted ", strftime('%a, %d %b %Y %H:%M:%S')
print
print
#######################################################################
# Routine 22: CONVERT DBF FILES TO EXCEL FILES ########################
#######################################################################
print '# Routine 22: CONVERT DBF FILES TO CSV FILES #################'
print
from datetime import datetime
from time import strftime
import arcgisscripting, os
gp = arcgisscripting.create()
gp.workspace = os.getcwd()
for table in os.listdir('.'):
    if table.endswith('dbf'):
        print table, 'converted to cvs format', strftime('%a, %d %b %Y %H:%M:%S')
        outFile = open(table[11:-17]+".csv", 'a')        
        fldList = []
        fld = gp.listFields(table)
        field = fld.next()
        while field:
            if field.name <> "FID" and field.name <> "Shape" and field.name <> "OID":
                fldList.append(field.name)
            field = fld.next()        
        total = len(fldList)
        count = 0
        for fieldName in fldList:            
            count = count+1            
            delimeter = ","
            if not count == total:
                outFile.write(fieldName+delimeter)
            else:
                outFile.write(fieldName+"\n")
        rows = gp.SearchCursor(table)
        row = rows.Next()
        while row:
            valList = []
            for fieldName in fldList:                
                delimeter = ","
                value = row.GetValue(fieldName)
                valList.append(value)            
            count = 0            
            for val in valList:                
                count = count+1
                if not count == total:
                    outFile.write(str(val)+delimeter)
                else:                    
                    outFile.write(str(val)+"\n")
            row = rows.Next()
print            
print "...yibbida, yibbida ...'dats all folks!"
print
```