# Модель

Определяет порядок и набор слоев составляющих нейронную сеть

* **Sequential** - последовательная модель с линейным стеком слоев
* **functional API** - на основе "функционального API" для построения более сложных моделей

# Слои

* Базовые
  * **Dense** - регулярный полносвязанный
  * **Activation**
  * **Dropout** - слой для предотвращения переобучения, случайным образом обнуляет заданную часть входных данных при каждом обновлении во время обучения и т.о. мешает коадаптации весов в слоях ([подробнее](http://www.cs.toronto.edu/~rsalakhu/papers/srivastava14a.pdf))
  * **Flatten**
  * **Reshape**
  * **Permute**
  * **RepeatVector** - повторяет входные данные n-раз
  * **Merge**
  * **Lambda**
  * 
* Рекурентныe
  * SimpleRNN - простая рекурентная сеть
  * GRU - Gated Recurrent Unit
  * LSTM - долгая краткосрочная память (Long Short-Term Memory)
    * [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
    * [LSTM Networks for Sentiment Analysis](http://deeplearning.net/tutorial/lstm.html)

* Свертка

* Шумогенерация
  * GaussianNoise
  * GaussianDropout

# Статьи

* https://www.packtpub.com/books/content/training-neural-networks-efficiently-using-keras
* http://machinelearningmastery.com/tutorial-first-neural-network-python-keras/
* https://uwaterloo.ca/data-science/sites/ca.data-science/files/uploads/files/keras_tutorial.pdf
* https://www.microway.com/hpc-tech-tips/keras-theano-deep-learning-frameworks/
