## Features
1. Description and [Social Connect links](http://www.programmableweb.com/) 
2. Blog (Internet links, articles, Learnings)
3. Connect Me Details
4. Projects/ Work Portfolio

- Use `easy_install` for Pyramid and not `pip`.

```
pip install "pyshop[waitress]"
kill -9 $(lsof -i :6543 | awk '{print $2}' | tail -1)
```

### pip vs easy_install conflict with pyramid
`pip` and `setup.py develop` should not to be mixed. The latter uses `easy_install` which is not compatible with pip in the case of **namespace packages** (these are packages that are installed as subpackages of another parent, such as zope.sqlalchemy installing only the .sqlalchemy part of the full zope.* package). Namespace packages will cause problems between pip and easy_install. On the other hand, most other packages will work fine with whatever system you choose but it's better for you to be consistent.

Another thing to double check is that you are actually installing the packages into your virtualenv. You should be able to open the python cli in your virtualenv and import the package. If you can't, then it's probably not installed.

``` shell
easy_install pyramid
easy_install waitress
pcreate -s starter StarterProject
cd StarterProject
python setup.py develop
```
[Reference](http://docs.pylonsproject.org/projects/pyramid-blogr/en/latest/summary.html)