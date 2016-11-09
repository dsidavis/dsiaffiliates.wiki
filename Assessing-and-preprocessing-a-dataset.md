We intend for this page to become a sort of guide, that would describe a protocol of what to do when you first get your hands on a dataset.

## What is the data?

Before trying to even (pre)process the dataset, one has to make sure they understand what they are working with. Here are a few good first questions to ask.

### Is there any metadata on the dataset?
You might be lucky enough that someone actually took the time to write up a description of the dataset.

### What is the format of the dataset?
Is it an n-dimension table? A set of documents?

### What is the data unit in your dataset?
Cells in an n-dimensional matrix? Documents?

### What are the types/classes of values in your dataset?
Is this column comprised of integers, strings, floating point numbers? What if an integer column has "NULL" strings for missing values?

### Do values look appropriate? What is the range of values for each data point?
For strings: 
* Are there empty strings?
* What is the minimum/maximum string length?
* Are there non-ASCII characters?

For numeric values:
* What is the minimum/maximum/average value?
* Are there zeroes? Negative values?
* Are there probabilities that _should_ be bounded by 0 and 1?
* Are values divided by a constant? ("per million" values, etc)

In general:
* Are there surprising values, that look like outliers/errors?
* Do you have variables that are identifiers?  Have you checked that they are actually unique?

### Is the dataset complete? Are there missing entries/values?
If so, how are missing values represented?
Common representations are: empty string, N/A, NA, NULL, None, 0

Knowing this is important down the line. You want to know how your tools are going to be handling missing values, and it might depend on the type of missing values.

### What is the size of the dataset?
Your dataset might be too big to even load in your computer. You might need to sample it in order to answer some of the above questions. Other solutions include streaming the dataset, whenever possible.

### For tabular data: 
* Are there colum/row identifiers?
* Is the indexing significant?
* Is the data relational, i.e. are there indirect connections between data items?

### A good plot is often an efficient way of answering some of the above questions.
[Add link to visualization methods page]

# Preprocessing of a dataset (cleaning, visualization)

If the need to clean the data ever arises, what are common concerns?

## Common string problems
* leading/trailing spaces
    + commong solution: remove any whitespace characters on either end of the string
        - Python: 
    ```python
        # Remove leading whitespace characters (whitespace to the left)
        my_string = mystring.lstrip()
        # Remove trailing whitespace characters (whitespace to the right)
        my_string = my_string.rstrip()
        # Remove whitespace characters on both sides
        my_string = my_string.strip()
    ```

* inconsistent capitalization
    + common solution: lowercase everything
        - Python: `my_string = my_string.lower()`



* typos, spelling mistakes
    common solution: dictionary-checking

* encoding (latin-1, ascii, utf-8)
    to process text, converting to unicode is generally a good idea

## Common numeric problems

[please add common numeric problems]
