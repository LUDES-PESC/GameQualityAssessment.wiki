- copy the following code into an empty file and run it as a python script

```python
import subprocess
import sys

#installing requests
subprocess.check_call([sys.executable,"-m","pip","install","chardet"])
subprocess.check_call([sys.executable,"-m","pip","install","idna"])
subprocess.check_call([sys.executable,"-m","pip","install","urllib3"])
subprocess.check_call([sys.executable,"-m","pip","install","certifi"])
subprocess.check_call([sys.executable,"-m","pip","install","requests"])

#installing openpyxl
subprocess.check_call([sys.executable,"-m","pip","install","et-xmlfile"])
subprocess.check_call([sys.executable,"-m","pip","install","jdcal"])
subprocess.check_call([sys.executable,"-m","pip","install","openpyxl"])

#installing beautifulsoup4
subprocess.check_call([sys.executable,"-m","pip","install","soupsieve"])
subprocess.check_call([sys.executable,"-m","pip","install","beautifulsoup4"])

#installing numpy
subprocess.check_call([sys.executable,"-m","pip","install","numpy"])

#installing scipy
subprocess.check_call([sys.executable,"-m","pip","install","scipy"])

#installing matplotlib
subprocess.check_call([sys.executable,"-m","pip","install","pyparsing"])
subprocess.check_call([sys.executable,"-m","pip","install","kiwisolver"])
subprocess.check_call([sys.executable,"-m","pip","install","six"])
subprocess.check_call([sys.executable,"-m","pip","install","cycler"])
subprocess.check_call([sys.executable,"-m","pip","install","python-dateutil"])
subprocess.check_call([sys.executable,"-m","pip","install","matplotlib"])

#installing python3-vote-core
subprocess.check_call([sys.executable,"-m","pip","install","python-graph-core"])
subprocess.check_call([sys.executable,"-m","pip","install","python3-vote-core"])

#installing psycopg2
subprocess.check_call([sys.executable,"-m","pip","install","psycopg2"])

#installing xlrd
subprocess.check_call([sys.executable,"-m","pip","install","xlrd"])

#installing wxPython
subprocess.check_call([sys.executable,"-m","pip","install","pillow"])
subprocess.check_call([sys.executable,"-m","pip","install","wxPython"])
```