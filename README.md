# Сайт грумера Аллы

Перед деплоем замените два шаблона во всех файлах:

    sed -i 's|{{SITE}}|https://ВАШ-АДРЕС|g; s|{{ADDRESS}}|ул. Такая-то, д. 1|g' index.html robots.txt sitemap.xml

`ВАШ-АДРЕС` без слэша в конце: `https://username.github.io/repo` или `https://домен.ру`.
