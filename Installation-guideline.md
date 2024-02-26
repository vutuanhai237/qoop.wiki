**Step 1**. Clone qsee to your base code
```
git clone https://github.com/vutuanhai237/qsee.git
```
**Step 2**. Install all needed packages.
```
cd qsee
pip install -r requirements.txt
```

**Step 3**. Define the path carefully. Example:
```
your_repo\
--codes\
  --a.py
  --b.py
  --qsee\
--dataset\
--images\
```
Then, if you want to use **qsee** in file a.py, you must add the below lines

```
import sys
sys.path.insert(0, '..')
```
