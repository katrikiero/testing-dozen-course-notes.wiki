## Checklist to get tooling installed:

1. * install [Visual Studio Code](https://www.linuxcapable.com/how-to-install-visual-studio-code-on-almalinux-8/)

1. * verify what is installed from terminal
- git --version = 2.31.1
- python --version = 3.9.14
- node --version = not installed -> install -> v16.17.1

1. * install tooling managing programmer tooling -> **en osannut**

1. * install tooling: git (win: download&install, mac: brew install git) -> **en osannut**

1. * install programming languages: python - > v2022.18.2

1. * install programming languages: nodejs -> version 1:16.17.1-1.el9_0.x86_64

Extra:
installed python3-pip-21.2.3-6.el9.noarch.

## Checklist for further configuring tooling:

1. * add local folder and open folder in vscode -> Katri eka
    
1. * change terminal on windows: git bash or cmd over powershell -> **?**

1. * add simple file.py with print('whatever') in it and run it from terminal with python file.py -> added file and code is:
`msg = ("Haha - onnistuinpas!")`
`print(msg)`

1. * sandbox your folder as python virtual environment with python -m venv .venv -> ok

1. * activate your virtual environment (win: restart terminal, mac: source .venv/bin/activate

1. * install dependencies: pytest -> pip install pytest

1. * create simple test_file.py with one test method def test_method(): pass -> ok

1. * run tests from terminal with pytest test_file.py -> ok, maybe notting happened 

1. *  define pytest as test framework for test lab in vscode to see test_files and test_method() in runner -> selected bottle from the left and the configure pytest as a test framework and it opens a new tab on top "test_file.py"

1. * create requirements.txt file and write in dependencies, each on own line: pytest, playwright, pytest-playwright -> ok

1. * install repo dependencies based on requirements.txt with pip install -r requirements.txt on terminal -> ok

1. * install playwright node tooling with `playwright install on terminal

1. * clone a project from github and open that folder in vscode, sandbox with virtual environment as before - ok

1. * make changes in files, try commit&sync in vscode -> ok, tested and have to do a fork

to commit successfully, define git.name and git.email from terminal [how to](https://linuxize.com/post/how-to-configure-git-username-and-email/)
    to sync successfully, create keys for github access on git bash [how to](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Extra practice:

    learn to navigate folders with cd .. and cd folder_name and check files in folder with win: dir, mac: ls / ls -la
    learn to use autocomplete - write only max 3 letters and allow tab to autocomplete

Extra test playwright operational without sample project:

    create test_playwright.py -file with from playwright_sync_api import Page and def test_pw(page: Page): and page.goto("https://exploratorytestingacademy.com") each on own line as the skeleton test case
    run tests pytest --headed test_playwright.py
    create pytest.ini -file with contents [pytest] and addopts = --headed --browser chromium --slowmo 2000 to continuously run tests showing the browser, using chromium and slowing steps by 2 seconds