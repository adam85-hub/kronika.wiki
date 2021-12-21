<h1>Kronika - RESTful API docs</h1>
<h2>Ogólne informacje</h2>
<p>
API służące do zapisu i odczytu wpisów do kroniki 
<a href="http://www.parafia-podlesie.pl/" target="_blank">Parafii Matki Boskiej Częstochowskiej w Katowicach Podlesiu</a>. 
Kronika znajduję się pod adresem <a href="http://fzskatowicepodlesie.pl/parafia/AAAA/">http://fzskatowicepodlesie.pl/parafia/AAAA/</a>.
</p>
<p>Api znajduje się pod adresem <a href="#">adres</a>.</p>
<h2>GET <b>/entries</b></h2>
<p>Pobiera wszytkie wpisy do kroniki zapisane na serwerze.</p>
<p>Format zwracanych danych: <b>json/text</b></p>
<p>Struktura zwracanego obiektu: [<a href="#struktura">Entry</a>, <a href="#struktura">Entry</a>, ..., <a href="#struktura">Entry</a>]</p>
<h2>GET <b>/entry/{<i>id</i>}</b></h2>
<p>Pobiera wpis do kroniki o podanym id.</p>
<p>Param: <i>id</i> - id wpisu do kroniki np. 2.</p>
<p>Format zwracanych danych: <b>json/text</b></p>
<p>Struktura zwracanego obiektu: <a href="#struktura">Entry</a></p>
<h2>GET <b>/entries/year/{<i>year</i>}</b></h2>
<p>Pobiera wszystkie wpisy do kroniki napisane w danym roku.</p>
<p>Param: <i>year</i> - rok w którym zostały napisane posty które chcemy pobrać np. 2019.</p>
<p>Format zwracanych danych: <b>json/text</b></p>
<p>Struktura zwracanego obiektu: [<a href="#struktura">Entry</a>, <a href="#struktura">Entry</a>, ..., <a href="#struktura">Entry</a>]</p>
<h2>GET <b>/entry/years</b></h2>
<p>Pobiera wszystkie lata w których były dodawane wpisy do kroniki.</p>
<p>Format zwracanych danych: <b>json/text</b></p>
<p>Struktura zwracanego obiektu: tablica liczb <b>[year1, year2, ..., yearN]</b> np. [2005, 2007, 2021]</p>
<h2>Entry</h2>
Struktura pliku .json zwracanego przez serwer:

     {
       "title": "Tytuł wpisu",
       "description": "Zawartość wpisu do kroniki",
       "date": "Data wydarzenia utworzonego w wpisie",
       "photos": ["link_do_zdjęcia_1", "link_do_zdjęcia_2"],
       "titlePhoto": "link_do_zdjęcia_tytułowego"
     }
