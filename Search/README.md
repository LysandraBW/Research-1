<h1>Research</h1>

<h3>"Search" Phase:</h3>
In this phase, and broadly speaking, we look for ecological papers about trait-mediated interaction (TMI). OpenAlex and Semantic Scholar are both sources that I've used to create a set of papers, but in this repository (and at this time), you'll see that I have only used OpenAlex. Below, I will outline the steps in this phase:</br>
    1. Fetch Papers</br>
    2. Remove Papers w/ Duplicate DOIs, Remove Papers w/ Missing Values</br>
    3. Remove Non-Ecological Papers w/ Zero Shot Classification</br>
    4. Expand Papers w/ Snowballing (Use References, Citations, or Both)</br>
</br>

I forgot to call the function that removes duplicate papers or papers with missing values, so the A- and B- files have (sadly) not been cleaned in this way. It is not **that** big of a deal, one could always call said function to clean the papers. Each file indicates what steps it has gone through, more or less. **The Sources.ipynb and DataFrame.ipynb files are the source code for this madness.** Removing non-ecological papers can take a long time, so the results are continuously saved (which explains the files with -1, -2, -3, and so on, these are the intermediate results of the filtering) in order to not lose a bunch of progress if something fails.

I've used a character prefix to separate different processes. Below, I'll try to note what's different about each process. <br>
**A**: OpenAlex, Used References for Snowballing <br> **B**: OpenAlex, Used Citations for Snowballing

<h3>"Analyze" Phase:</h3>
In this phase, we assess the papers identified from the previous phase. Papers that have an example of TMI (or have a higher chance of having an example) are given a higher value, whereas papers that do not have an example of TMI (or have a smaller chance of having an example) are given a smaller value.
