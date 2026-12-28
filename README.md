# ECE595 Lab 0 -- Chisel Lab
Lab 0: Chisel Lab for Purdue ECE595 IC Design and Tapeout: 28nm SOC

## Binder
The binder link is available here: [https://mybinder.org/v2/gh/kimdongyoon310/chisel-labs/HEAD?urlpath=lab]
* Binder will discard any work after 10 minutes of idle time, for prolonged work, we highly suggest you [setup locally](#local-installation).

* On the Launch page (if you don't see this, click the "+" button on the top tabs bar), Click "Terminal". If you don't see the bar at the top, you might need to exit "Simple" mode using the dial at the bottom left of your window.

<img src="./images/Launcher.png">

* Once cloned, `cd` into the lab folder, run `chmod +x bInstall.sh`, then `./bInstall.sh`. This installs the Scala kernel onto your Jupyter Notebook instance.
* After installation, open **part1/part1.ipynb** (NOT **part0/part0.ipynb**) to get started! 


## Local Installation
- To avoid [Binder's](#setup-for-non-berkeley-students) limitation of discarding work after 10 minutes of idle time, you can set up a local development environment.
- For local development the install script will install JupyterLab to a virtual environment assuming python3 is available and will install the Scala kernel 'Almond'.
- To run the script run via commandline: `./install.sh`.
- Activate the environment via `source chisel_nb_env/bin/activate`.
- Start Jupyter Notebook via `jupyter notebook` then navigate to the provided url in your browser.
- Use the file browser to navigate to the lab.

## Submission
- Submit .ipynb files for part1 ~ part5


## Acknowledgements
* This git is adopted from UC Berkeley's ee194-tapeout course. (https://github.com/ucb-ee194-tapeout/chisel-labs)
* `resource/chisel_deps.sc` and `binder` configs are borrowed from the Chisel bootcamp: https://github.com/freechipsproject/chisel-bootcamp
* This series of labs is adapted from [Scott Beamer](https://scottbeamer.net/)’s [CSE 228A - Agile Hardware Design](https://github.com/agile-hw) lecture demos + labs, with inspiration from the [FreeChipsProject Chisel bootcamp](https://github.com/freechipsproject/chisel-bootcamp).
