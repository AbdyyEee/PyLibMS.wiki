MSBP, short for **M**essage *S*tudio *B*inary *P*roject is a file format used to store metadata for [MSBT](./MSBT) files. PylibMS offers several functions used for dealing with these files. 

# Reading
```py
from lms.project.msbpread import read_msbp_path

msbp = read_msbp_path("path/to/file.msbp")
```
A `BinaryIO` stream object can be passed in or raw bytes when reading.
```py
stream = b"" # Data here
msbt = read_msbp(stream) 

stream = memoryview(b"")
msbt = read_msbp(stream) 

stream = BytesIO(b"")
msbt = read_msbp(stream) 
```
```
