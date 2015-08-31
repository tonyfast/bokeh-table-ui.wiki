# The application

This Flask application runs a web service in an conda environment.  The web service interacts with Bokeh and Blaze.

It was very easy to deploy a working application in a Conda environment to Heroku with [Heroku Conda Buildpack](https://github.com/kennethreitz/conda-buildpack)

```
heroku create --app bkt --buildpack https://github.com/kennethreitz/conda-buildpack.git
heroku config:add BUILDPACK_URL=https://github.com/kennethreitz/conda-buildpack.git
```

# ``conda-buildpack``





Conda-buildpack's instructions provided _almost_ everything necessary for the application to work.  

## ``Procfile``

```
web: python app.py
```


## Other Resources


* [Heroku Toolbelt](https://toolbelt.heroku.com/)