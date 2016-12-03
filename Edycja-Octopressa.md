Jak włączyć się w tworzenie strony
----------------------------------
Strona działa na <a href="http://octopress.org/">Octopressie</a>, co oznacza, że strony i wpisy tworzone są w markdownie, na podstawie którego generowany jest HTML.

Aby dodać nowy wpis lub inne zmiany na stronie, należy (UWAGA: Octopress nie działa pod Windows):

1. Mieć Ruby >= 2
2. Ściągnąć repozytorium lokalnie
3. cd zielona-gora-jug.github.io
4. git checkout source
5. Dokonać zmian w branchu source (http://octopress.org/docs/blogging/)
6. Sprawdzić zmiany lokalnie (rake preview)
7. Stworzyć pull requesta

Deployowanie bloga (użytkownicy z właściwymi uprawnieniami):

1. git clone https://github.com/zielona-gora-jug/zielona-gora-jug.github.io.git
2. cd zielona-gora-jug.github.io
3. git checkout source
4. mkdir _deploy
5. cd _deploy
6. git init
7. git remote add -t master -f origin https://github.com/zielona-gora-jug/zielona-gora-jug.github.io.git
8. rake gen_deploy
