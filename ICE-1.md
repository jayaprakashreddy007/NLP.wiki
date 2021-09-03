## Team Members
* Ayyappa Ankishetty
* Divya Geethanjali Birudharaju
* Jaya Prakash Reddy Gade


## Questions
### 1. Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution?
* Stopwords are words that appear frequently in a text but provide no new or valuable information.
* The performance of the NLP model is unquestionably improved by lowering the data set size by deleting stopwords. Stopwords appear more frequently, which has an impact on the outcome. As a result, it is preferable to eliminate the stopwords and conduct frequency distribution.

### 2. Based on high frequency words what information you can extract from the graph?
* It's easier to figure out what the information is about based on the frequency of the words. High Frequency words in my graph are Starship, flight, reusable, designed, carry, crew, cargo, Mars, launch, ftPAYLOAD, payload, rendering.
* I can understand that the spacex web page is about starship flight and its related information like design, crew, etc...

### 3. Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?
* Yes, we can provide different visualizations for frequency distribution and Example is provided in results section.


## Code and Results
`#importing the required libraries`
`import urllib.request`
`from bs4 import BeautifulSoup`
`import html5lib`
`import matplotlib.pyplot as plt`
`import nltk`
`nltk.download('stopwords') #downloading the stopwords from nltk library`

`#reading the html text from the url given`
`result = urllib.request.urlopen('https://www.spacex.com/vehicles/starship/')`
`html = result.read()`

`#removing the html syntax from the html code`
`soup = BeautifulSoup(html,"html5lib")`
`text = soup.get_text(strip=True)`

`#spliting the clear text and frequency distubuting it`
`tokens = text.split()`
`freq = nltk.FreqDist(tokens)`

`delete = []`

`#printing the words with only alphabets and there occurences which occur atleast 5 times, appending unwanted words to delete list`
`print("Frequency Occurences with stopwords")`
`for key,val in freq.items():`
    `if(val>=5 and key.isalpha()):`
        `print(str(key) + ":" + str(val))`
    `else:`
        `delete.append(key)`

`#deleting the unwanted words from dictionary freq`
`for key in delete: del freq[key]`

`#copying the contents from dictionary freq`
`clean_freq = freq.copy()`

`#removing the stopwords from dictionary clean_freq `
`for key in freq:`
    `if key.lower() in nltk.corpus.stopwords.words('english'):`
        `del clean_freq[key]`

`#printing the words without stopwords aand there occurences`
`print("\nFrequency Occurences without stopwords")`
`for key,val in clean_freq.items():`
    `print(str(key) + ":" + str(val))`

`#creating the plot figure and the axies in plot`
`fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)`

`#plotting the ax1 with title and y label `
`x, y = zip(*sorted(freq.items(), key=lambda item: item[1], reverse=True)) `
`ax1.set(title='Frequency Occurences with stopwords',)`
`ax1.plot(x[:10 if len(x) >= 10 else len(x)], y[:10 if len(y) >= 10 else len(y)])`
`ax1.set_ylabel('OCCURENCES')`

`#plotting the ax2 with title`
`ax2.set(title='Frequency Occurences with stopwords',)`
`ax2.bar(x[:10 if len(x) >= 10 else len(x)], y[:10 if len(y) >= 10 else len(y)])`

`#plotting the ax3 with title and y label `
`x, y = zip(*sorted(clean_freq.items(), key=lambda item: item[1], reverse=True)) `
`ax3.set(title='Frequency Occurences without stopwords')`
`ax3.plot(x[:10 if len(x) >= 10 else len(x)], y[:10 if len(y) >= 10 else len(y)])`
`ax3.set_ylabel('OCCURENCES')`

`#plotting the ax4 with title `
`ax4.set(title='Frequency Occurences without stopwords',)`
`ax4.pie(y[:10 if len(y) >= 10 else len(y)], labels = x[:10 if len(x) >= 10 else len(x)])`

`plt.show()`
* [Click here for Code to ICE-1](https://github.com/jayaprakashreddy007/NLP/blob/main/ICE-1/ICE-1.py)
* Results from code execution:

![](https://github.com/jayaprakashreddy007/NLP/blob/main/ICE-1/ICE-1.png)
