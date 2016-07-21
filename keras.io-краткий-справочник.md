# Модель

Определяет порядок и набор слоев составляющих нейронную сеть

* Последовательная (Sequential) - модель с линейным стеком слоев
* На основе "функционального API" (functional API) - предназначена для построения более сложных моделей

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
