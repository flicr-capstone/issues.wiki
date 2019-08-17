# Setting up your Development Environment

For the best results, you should have a directory structure similar to the following:

- Capstone
  - client (git repo)
  - server (git repo)

## Client environment

Ensure you have node: `node --version` should return at least 10, preferably 12. If you don't have node, you can [download it](https://nodejs.org/en/).

Then: 
```
cd /path/to/client
```

From the client directory, run the following commands:
```
npm install -g @angular/cli
npm install
```

From there, you can start a local development server with: 
```
ng serve
```

## Server environment

Ensure you have python 3.7 with `python --version`.

Ensure you have `lsyncd`. If you don't have it, you can install it with `apt` or `brew`.

Create a virtualenv in the server project and activate it:
```
cd /path/to/server
python -m venv /path/to/venv
source /path/to/venv/bin/activate
```
**Aside: Every time you work on the server project you should run the `source` command.**

You should see a parenthetical at the beginning of your shell prompt.

### Installing git hooks
To install git hooks, run:
```
pre-commit install
```
This will enable automatic reformatting and error checking of your changes before committing.

### Running Locally
To run locally, all you need is 
```
make run
```

### Running on Raspberry Pi

If you need to work on the embedded parts of the app you will need to run on the Raspberry Pi. To auto-deploy your changes to the raspberry pi, you can use `lsyncd`. Copy `deploy/lsyncd.conf.lua.example` to `deploy/lsyncd.conf.lua` and ensure everything in that configuration file is correct.

Now all you will need to do to turn on automatic deploying is to go open a new terminal and run: 
```
make deploy
```
You can use `^C` to stop auto-deploying.


# IDEs / Text Editors
Of course, you can use whatever you want. The git hooks on both projects ensure that your code is properly styled and linted before it enters source control.

If you want to use IDEA, ask Michael for his project configuration files.
Otherwise, you're on your own. In whatever editor you choose, look for the following plugins:

- Prettier
- Pylint
- YAPF
- TSLint