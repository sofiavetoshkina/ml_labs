# Исходные данные

## Yeast

Файл в папке — оригинальный CSV из UCI. Источник: Kenta Nakai, *Yeast*, UCI Machine Learning Repository, 1991. Лицензия CC BY 4.0. [Карточка набора](https://archive.ics.uci.edu/dataset/110/yeast) · [DOI](https://doi.org/10.24432/C5KG68)

Если файл отсутствует, из корня проекта выполните:

~~~bash
curl -fL 'https://archive.ics.uci.edu/static/public/110/data.csv' -o data/yeast.csv
~~~

## Sephora Products and Skincare Reviews

Нужен оригинальный файл product_info.csv (8 494 товара). Скачайте его со страницы набора и поместите в эту папку. Файлы с отзывами для лабораторных не нужны. [Каталог nadyinky на Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)

Отдельный файл можно получить через адрес загрузки Kaggle. В проверенном запуске сервер вернул ZIP с одним CSV.

~~~bash
curl -fL 'https://www.kaggle.com/api/v1/datasets/download/nadyinky/sephora-products-and-skincare-reviews/product_info.csv' -o /tmp/sephora-product-info.zip
unzip -jo /tmp/sephora-product-info.zip product_info.csv -d data
~~~

Если Kaggle перенаправляет на страницу входа, войдите на сайте, откройте список файлов набора и скачайте product_info.csv через интерфейс. Загрузки каталога исключены из Git.
