（1）词频（Term Frequency，TF）指的是某一个给定的词语在该文件中出现的频率。即词w在文档d中出现的次数count(w, d)和文档d中总词数size(d)的比值。
$$
tf(w, d) = \frac{count(w, d)}{size(d)}
$$

（2）逆向文件频率（Inverse Document Frequency，IDF）是一个词语普遍重要性的度量。某一特定词语的IDF，可以由总文件数目除以包含该词语之文件的数目，再将得到的商取对数得到。即文档总数n与词w所出现文件数docs(w, D)比值的对数。

$$
idf = \log{\frac{n}{docs(W, D)}}
$$

- `CountVectorizer`是通过`fit_transform`函数将文本中的词语转换为词频矩阵，矩阵元素`a[i][j]`表示`j`词在第`i`个文本下的词频。即各个词语出现的次数，通过`get_feature_names()`可看到所有文本的关键字，通过`toarray()`可看到词频矩阵的结果。
- `TfidfTransformer`是统计`vectorizer`中每个词语的`tf-idf`权值

