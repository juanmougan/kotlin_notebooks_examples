# Example 1: using `Kandy` and a static file

This example is quite canonical. It just reads data from a CSV file, creates a [DataFrame](https://github.com/Kotlin/dataframe) from it, and then plots it using [Kandy](https://kotlin.github.io/kandy/welcome.html)

### Resources used

https://kotlinlang.org/docs/kotlin-notebook-add-dependencies.html#add-kotlin-dataframe-and-kandy-libraries-to-your-kotlin-notebook

## Running from command line

Human TODO: verify these steps, look like Claude's being delulu!
Here are the commands to run your Kotlin notebook from the command line:

### Install Kotlin Jupyter Kernel

1. Create virtual environment
```
python3 -m venv jupyter_env
```
2. Activate environment
```
source jupyter_env/bin/activate
```
3. Install Jupyter and Kotlin kernel
```
pip install jupyter kotlin-jupyter-kernel
```

### Run Notebook Commands

1. Activate the environment first
```source jupyter_env/bin/activate```

2. 
    a. Option 1: Start Jupyter server (opens in browser)
   ```jupyter notebook notebook.ipynb```

    b. Option 2: Start without opening browser
```jupyter notebook notebook.ipynb --no-browser```

# Option 3: Execute notebook and convert to script
```jupyter nbconvert --to script notebook.ipynb --execute```

# Option 4: Execute notebook in place (updates the .ipynb file)
```jupyter nbconvert --to notebook notebook.ipynb --execute --inplace```

# Option 5: Execute and export to HTML
```jupyter nbconvert --to html notebook.ipynb --execute```

The server will run at http://localhost:8888 with a token for access.
