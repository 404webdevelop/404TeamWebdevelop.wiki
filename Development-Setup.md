##Development Setup

```$ cd project/root```

Install virtual environment:

```$ virtualenv .venv```

The reason I suggest making our virtual env called ```.venv``` is it is in the ```.gitignore``` file

Activate virtual env:

```$ source .venv/bin/activate```

Install dependencies:

```$ pip install -r requirements.txt```

Test whether the virtual env is working:

```$ which python```

Deactivate:

```$ deactivate```