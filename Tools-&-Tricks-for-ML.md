* [Five-number summary](https://en.wikipedia.org/wiki/Five-number_summary)
* [Histogram](https://en.wikipedia.org/wiki/Histogram)
* [Line chart](https://en.wikipedia.org/wiki/Line_chart)
* [Box plot](https://en.wikipedia.org/wiki/Box_plot)
* [Scatter plot](https://en.wikipedia.org/wiki/Scatter_plot)







* [Command Line Tricks For Data Scientists](https://medium.com/@kadek/command-line-tricks-for-data-scientists-c98e0abe5da) 
	* **ICONV :** takes text in one encoding and outputs the text in another. 
		```
		# Converting -f (from) latin1 (ISO-8859-1)
		# -t (to) standard UTF_8
		iconv -f ISO-8859-1 -t UTF-8 < input.txt > output.txt
		```
	* **HEAD :**
		```
		# Prints out first 10 lines
		head filename.csv
		# Print first 3 lines
		head -n 3 filename.csv
		#changes the delimiter of a file from commas to pipes
		head mydata.csv | sed 's/,/|/g'
		```
	* **TR :**
		```
		# Converting a tab delimited file into commas
		cat tab_delimited.txt | tr "\\t" "," > comma_delimited.csv

		# Converting all upper case letters to lower case
		cat filename.csv | tr '[A-Z]' '[a-z]'
		```
	* **WC :**
		```
		# Will return number of lines in CSV
		wc -l gigantic_comma.csv

		# print the byte counts
		wc -c

		# print the character counts
		wc -m

		# print length of longest line
		wc -L

		# print word counts
		wc -w
		```
	* **SPLIT :**
		```
		# We will split our CSV into new_filename every 500 lines
		split -l 500 filename.csv new_filename_
		# filename.csv
		# ls output
		# new_filename_aaa
		# new_filename_aab
		# new_filename_aac

		#split by certain byte size
		split -b

		#generate suffixes of length N
		split -a

		#split using hex suffixes
		split -x
		```  

		Two quirks are the naming convention and lack of file extensions. The suffix convention can be numeric via the -d flag. To add file extensions, you’ll need to run the following find command. It will change the names of ALL files within the current directory by appending .csv, so be careful.
		```
		find . -type f -exec mv '{}' '{}'.csv \;
		# ls output
		# filename.csv.csv
		# new_filename_aaa.csv
		# new_filename_aab.csv
		# new_filename_aac.csv
		```

	* **SORT & UNIQ :**
		```
		# Sorting a CSV file by the second column alphabetically
		sort -t, -k2 filename.csv
		# Numerically
		sort -t, -k2n filename.csv
		# Reverse order
		sort -t, -k2nr filename.csv
		```

		Useful options:
		* ``sort -f`` ignore case
		* ``sort -r`` reverse sort order
		* ``sort -R`` scramble order
		* ``uniq -c`` count number of occurrences
		* ``uniq -d``only print duplicate lines

	* **CUT :** for removing columns  

	* **PASTE :** Paste is a niche command with an interesting function. If you have two files that you need merged, and they are already sorted, paste has you covered.

	* **JOIN :** Join is a simplistic, quasi-tangential, SQL. The largest differences being that joinwill return all columns and matches can only be on one field. By default, join will try and use the first column as the match key. 

	* **GREP :** Global search for a regular expression and print, or grep

	* **SED :** At its core sed is a stream editor that operates on a line-by-line basis. It excels at substitutions, but can also be leveraged for all out refactoring.

	* **[AWK](https://www.tutorialspoint.com/awk/awk_basic_syntax.htm) :** The best for last. Awk is much more than a simple command: it is a full-blown language.  

		Common use cases for awk include:
		* Text processing
		* Formatted text reports
		* Performing arithmetic operations
		* Performing string operations
