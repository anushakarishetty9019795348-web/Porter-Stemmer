import nltk
nltk.download('punkt')

from nltk.stem import PorterStemmer, SnowballStemmer, LancasterStemmer

ps = PorterStemmer()

words = ["playing", "played", "happiness", "connected"]
print("\nPorter Stemmer\n")
for w in words:
    print(w, "->", ps.stem(w))

ss = SnowballStemmer("english")

words = ["playing", "running", "happiness", "studies"]
print("\nSnowball Stemmer\n")
for w in words:
    print(w, "->", ss.stem(w))

ls = LancasterStemmer()

words = ["playing", "running", "maximum", "happiness"]
print("\nLancaster Stemmer\n")
for w in words:
    print(w, "->", ls.stem(w))

print("\nRule Based Stemming\n")

class SimpleStemmer:

    def stem(self, word):
        word = word.lower()

        if word.endswith("sses"):
            word = word[:-2]
        elif word.endswith("ies"):
            word = word[:-3] + "i"
        elif word.endswith("ss"):
            pass
        elif word.endswith("s"):
            word = word[:-1]

        if word.endswith("ing"):
            word = word[:-3]
        elif word.endswith("ed"):
            word = word[:-2]

        if len(word) > 2 and word[-1] == word[-2]:
            word = word[:-1]

        if word.endswith("y"):
            word = word[:-1] + "i"

        return word
stemmer = SimpleStemmer()

words = [
    "computers", "computing", "computed",
    "flies", "cries", "boxes",
    "running", "hopping", "happy"
]

for w in words:
    print(w, "→", stemmer.stem(w))