# Corpus of Publicly Available Simulink Models

We present the largest (June 13, 2018) corpus of publicly available Simulink Models!

## Simulink Models

Most of the Simulink projects allow sharing of their models; for these projects we have shared them as-is.

For some of the GitHub projects we could not find a license, consequently, we were not able to share these projects. However, we developed a script which can be used to clone the projects with ease. Use the `parse_github_repos` method from the `analyze_complexity_cfg` class for this. The `github_data.mat` file is available in the corpus.

[Download models](https://drive.google.com/drive/folders/0ByjpWd4Nz7vtd0M1THRaRmF4c1k)

[Download meta information dataset](https://zenodo.org/record/1288778#.WyFbmCAnYuU)

## Getting the Tool

Use our tool (clone or download from this GitHub repository) to reproduce the model-metrics and use other utilities (e.g. cloning all GitHub models). Requires MATLAB R2017a.

## Downloading models from the GitHub repositories

As we were not certain of some GitHub projects' license, we did not include them in the downloadable model archive. Instead, please execute the following code to automatically download these:

Download our project's code first, then `cd ` to the code directory and then execute the following in a MATLAB command window:

    CORPUS_HOME = /root/directory/where/you/want/to/download/these/models; % destination
    copyfile('slsf/+corpus/github_data.mat', './');
    addpath slsf;
    target_dir = 'github';
    mkdir(CORPUS_HOME, target_dir);
    corpus.checkout_github_repos([CORPUS_HOME filesep target_dir]);

## Old website

The [old site](https://github.com/corpussimulink/corpus/wiki) contains useful information to reproduce the correlation analysis study from our SEsCPS (at ICSE 2018) [paper](http://conferences.computer.org/icse-w/2018/#!/author-index).
 