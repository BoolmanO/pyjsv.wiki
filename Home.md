## Welcome to the pyjsv wiki!
read the readme.md to understand the basic concepts

IJsonLikeObj
(pyjsv.classes.interfaces.py)

An abstract class that implements a base interface:

- statics:
    - upload_from_str(str) -> Self
    - upload_from_dict(dict) -> Self
    - upload_from_file(os.PathLike) -> Self

- methods:
    - save_file(os.PathLike) -> None // saves the file of its extension to the given path
    - get_dict() -> dict

SimpleJson(_IJsonLikeObj)
(pyjsv.classes.jsv_json.py)
- implement _IJsonLikeObj with no changes


SimpleXml
- statics:
    - upload_from_str(str, text_kw: str, attrs_pref: str) -> Self
    - upload_from_dict(dict, text_kw: str, attrs_pref: str) -> Self
    - upload_from_file(os.PathLike, , text_kw: str, attrs_pref: str) -> Self

- methods:
    - get_xml() -> str // return xml
    - save_file(os.PathLike) -> None // saves the file of its extension to the given path
    - get_dict() -> dict


You can convert xml into dict
```python
import requests
from pyjsv import SimpleJson, SimpleXml

url = "https://iss.moex.com/iss/history/engines/stock/markets/index/securities.xml?date=2022.12.12"
my_data = SimpleXml.upload_from_str(requests.get(url).text)
print(my_data.get_dict())
```

And dict into xml
```python
import requests
from pyjsv import SimpleJson, SimpleXml

url = "https://iss.moex.com/iss/history/engines/stock/markets/index/securities.json?date=2022.12.12"
my_data = SimpleXml.upload_from_dict(requests.get(url).json())
print(my_data)
```
## SimpleXml FAQ

#### What is text_kw?
A: text_kw defines the name of a dictionary key that stores data with the text of a specific tag

#### What is attrs_pref?
A: attrs_pref is an attribute prefix, 
   it is necessary in order to be able to distinguish between the attributes of the tag itself and its children
   
#### How can i load a dict into xml format without errors?
A: Suppose you have the following dict:
```json
{"data": 
    {"developers": [
        {"country": "USA", "rank": "Senior", "name": "Jony"},
        {"country": "Russia", "rank": "Senior", "name": "Boris"}
        ]
    }
}
```

   Are you expecting to receive:
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <data>
        <developers country="USA" rank="Senior">Jony</developers>     
        <developers country="Russia" rank="Senior">Boris</developers> 
    </data>
```
    

To serialize correctly and place for example the name field in the text value of the tag, you must specify text_kw
and add a prefix to the expected attributes in the dictionary, by default @
    
updated dict (let's assume it is in some_values ​​variable):
```json
    {"data": 
        {"developers": [
            {"@country": "USA", "@rank": "Senior", "name": "Jony"},
            {"@country": "Russia", "@rank": "Senior", "name": "Boris"}]
        }
    }
```
python:
```python
    sx = SimpleXml.upload_from_dict(some_values, text_kw="name")
```