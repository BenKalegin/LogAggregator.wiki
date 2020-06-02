Given the text line of the log entry, we make set of hashes.

* Tokenize the input using popular set of char separators.
* Reduce noice by replacing sets of numbers and special characters with special tag.
* Arrange tokens in 3-grams using regular shingling algorithm
* Make 2-grams from 3-grams by masking one of the token. 
* Merge 2-grams to have one string
* calculate the hash of the string
 

[[https://github.com/BenKalegin/LogAggregator/blob/master/docs/Make%20set%20of%20hashes%20of%20the%20log%20entry.png|alt=octocat]]