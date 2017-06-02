          
          path = nltk.data.find('corpora/gutenberg/melville-moby_dick.txt')
          raw = open(path, 'rU').read()
          print(raw)

##Tokenize##
          tokens = nltk.word_tokenize(raw)
          words = [w.lower() for w in tokens]
          vocab = sorted(set(words))
          print (vocab)

##Tagging##
          nltk.pos_tag(token)