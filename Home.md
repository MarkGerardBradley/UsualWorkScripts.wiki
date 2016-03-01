### Extract ERMapper Vector Path/Row Dates 
```
'''
Mark Bradley

Program Purpose:
Reads the 28 erv bnd files and extracts the pertinent tile, path, row and dates data
to a single Excel document called: Median_Dates_Excel.xls

Program Use:
- No editing of the script.
- Simply run this script in the same folder as the erv bnd files.

Output:
All output files in: CurrentWorkingDirectory\Median_Dates
Creates 28 tile worksheet: Median_Dates.xls

'''

import os, os.path, sys, csv, glob, time, xlwt, xlrd, shutil
from datetime import datetime
from time import strftime

print 'wait...'

cwd = os.getcwd()
log = cwd + '\median_dates_log.txt'
output = cwd + "\\" + "Median_Dates"
saved = output + "\Median_Dates.xls"

TILES = ['sd52', 'sd53', 'se51', 'sd54' ,'se52', # 28 NCAS Tiles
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
        Median_Dates = output + "\\" + "Median_Dates_Excel.xls"             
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
November 2015

Latest_Date.py

Program purpose:
Enables rapid latest Landsat aquisition date derived from the erv bnd text outputs.

Program use:
- No editing of the script.
- First run ERV_Extract.py in same folder as the erv bnd files.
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
