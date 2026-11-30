# Exercícios MongoDB: Indicados ao Oscar

## Nível 1: Primeiros Passos

### 1.1 Quantos registros existem na coleção de indicados ao Oscar?

```js
db.OSCAR.countDocuments();
```

**Resultado:** No arquivo-base original está 10.889 (11.143 depois do exercício 1.6).

### 1.2 Quais são as diferentes categorias de premiação que existem no banco de dados? Liste todas as categorias únicas.

```js
db.OSCAR.distinct("categoria");
db.OSCAR.distinct("categoria").length;
```

**Resultado:** São 115 categorias na primeira consulta (116 depois do 1.6, que traz a nova categoria CASTING).

### 1.3 Qual foi o primeiro ano de cerimônia do Oscar registrado na base?

```js
db.OSCAR.find({}, { _id: 0, ano_cerimonia: 1, cerimonia: 1 }).sort({ ano_cerimonia: 1 }).limit(1);
```

**Resultado:** Foi 1928.

### 1.4 Qual foi o último ano de cerimônia registrado na base?

```js
db.OSCAR.find({}, { _id: 0, ano_cerimonia: 1, cerimonia: 1 }).sort({ ano_cerimonia: -1 }).limit(1);
```

**Resultado:** No exercício atualizado, foi no ano de 2026 (98ª), antes era o ano de 2024.

### 1.5 Quantas cerimônias do Oscar estão registradas no total?

```js
db.OSCAR.distinct("cerimonia").length;
```

**Resultado:** 96 no total (98 depois do exercício 1.6).

### 1.6 Atualize os registros da coleção com os dados do Oscar 2025 e 2026 (pesquise os indicados e adicione-os).

**Resultado:** Foram 254 registros adicionados: 125 da 97ª cerimônia (2025, 28 vencedores) e 129 da 98ª (2026, 29 vencedores, com empate em curta live action). Inclui as categorias competitivas e os prêmios honorários.

## Nível 2: Explorando Categorias

### 2.1 Quantas indicações existem para cada categoria? Agrupe por categoria e ordene da mais frequente para a menos frequente.

```js
db.OSCAR.aggregate([{ $group: { _id: "$categoria", total: { $sum: 1 } } }, { $sort: { total: -1 } }])
```

**Resultado:** 116 categorias. As 6 primeiras: DIRECTING 479, FILM EDITING 460, ACTOR IN A SUPPORTING ROLE 450, ACTRESS IN A SUPPORTING ROLE 450, BEST PICTURE 391, DOCUMENTARY (Short Subject) 378.

### 2.2 Qual categoria teve mais indicações ao longo da história do Oscar?

```js
db.OSCAR.aggregate([
  { $group: { _id: "$categoria", indicacoes: { $sum: 1 } } },
  { $sort: { indicacoes: -1 } },
  { $limit: 1 }
]);
```

**Resultado:** DIRECTING, com 479 indicações (469 na base original).

### 2.3 Qual categoria teve menos indicações ao longo da história?

```js
db.OSCAR.aggregate([
  { $group: { _id: "$categoria", indicacoes: { $sum: 1 } } },
  { $group: { _id: "$indicacoes", categorias: { $push: "$_id" } } },
  { $sort: { _id: 1 } },
  { $limit: 1 }
]);
```

**Resultado:** Empate com 1 indicação: AWARD OF COMMENDATION, GORDON E. SAWYER AWARD, SPECIAL ACHIEVEMENT AWARD (Sound Editing) e SPECIAL ACHIEVEMENT AWARD (Sound Effects).

### 2.4 A partir de que ano a categoria "ACTRESS" deixou de existir? (Dica: procure a última cerimônia com essa categoria)

```js
db.OSCAR.aggregate([
  { $match: { categoria: "ACTRESS" } },
  {
    $group: {
      _id: "$categoria",
      primeiro_ano: { $min: "$ano_cerimonia" },
      ultimo_ano: { $max: "$ano_cerimonia" }
    }
  }
]);
```

**Resultado:** A última cerimônia com a categoria ACTRESS foi 1976. A partir de 1977, aparece ACTRESS IN A LEADING ROLE.

### 2.5 Quais categorias existiam na primeira cerimônia (1928) e não existem mais hoje?

```js
const atuais = db.OSCAR.distinct("categoria", { ano_cerimonia: { $gte: 2020 } });
db.OSCAR.distinct("categoria", { ano_cerimonia: 1928, categoria: { $nin: atuais } });
```

**Resultado:** Na análise feita, as categorias antigas que não aparecem na cerimônia mais recente foram: ACTOR; ACTRESS; ART DIRECTION; DIRECTING (Comedy Picture); DIRECTING (Dramatic Picture); ENGINEERING EFFECTS; OUTSTANDING PICTURE; SPECIAL AWARD; UNIQUE AND ARTISTIC PICTURE; WRITING (Adaptation); WRITING (Original Story); WRITING (Title Writing).

### 2.6 Liste todas as categorias que contêm a palavra "DIRECTING" no nome.

```js
db.OSCAR.distinct("categoria", { categoria: /DIRECTING/i });
```

**Resultado:** DIRECTING; DIRECTING (Comedy Picture); DIRECTING (Dramatic Picture).

## Nível 3: Atores e Atrizes famosas

### 3.1 Quantas vezes Natalie Portman foi indicada ao Oscar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Natalie Portman/i })
```

**Resultado:** 4 indicações: 3 como atriz e 1 como produtora da animação Arco, em 2026 (3 na base original).

### 3.2 Quantos Oscars Natalie Portman ganhou?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Natalie Portman/i, vencedor: 1 });
```

**Resultado:** Ela ganhou 1 vez, por Black Swan, na cerimônia de 2011.

### 3.3 Em quais anos e por quais filmes Natalie Portman foi indicada?

```js
db.OSCAR.find(
  { nome_do_indicado: /Natalie Portman/i },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:** Foi indicada na categoria *Actress in a Supporting Role* por *Closer* (2005) e em *Actress in a Leading Role* por *Jackie* (2017), vencendo o prêmio de *Actress in a Leading Role* por sua atuação em *Black Swan* (2011).

### 3.4 Liste todas as indicações de Natalie Portman mostrando: ano, categoria, filme e se venceu.

```js
db.OSCAR.find(
  { nome_do_indicado: /Natalie Portman/i },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:**

- 2005: *Closer* — Indicada a *Actress in a Supporting Role*
- 2011: *Black Swan* — Vencedora de *Actress in a Leading Role*

- 2017: *Jackie* — Indicada a *Actress in a Leading Role*

### 3.5 Quantas vezes Viola Davis foi indicada ao Oscar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Viola Davis/i });
```

**Resultado:** Ela foi indicada 4 vezes.

### 3.6 Quantos Oscars Viola Davis ganhou?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Viola Davis/i, vencedor: 1 });
```

**Resultado:** Viola Davis ganhou 1 vez.

### 3.7 Por quais filmes Viola Davis foi indicada?

```js
db.OSCAR.find(
  { nome_do_indicado: /Viola Davis/i },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:** Doubt (2009), The Help (2012), Fences (2017) e Ma Rainey’s Black Bottom (2021).

### 3.8 Amy Adams já ganhou algum Oscar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Amy Adams/i, vencedor: 1 });
```

**Resultado:** Não, segundo a pesquisa, ela nunca ganhou.

### 3.9 Quantas vezes Amy Adams foi indicada sem ganhar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Amy Adams/i, vencedor: 0 });
```

**Resultado:** Ela foi indicada 6 vezes

### 3.10 Denzel Washington já ganhou algum Oscar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Denzel Washington/i, vencedor: 1 });
```

**Resultado:** Sim, ganhou 2 Oscars de atuação por: Glory e Training Day.

### 3.11 Quantas vezes Denzel Washington foi indicado ao Oscar?

```js
db.OSCAR.countDocuments({ nome_do_indicado: /Denzel Washington/i });
```

**Resultado:** Ele teve 10 indicações: 9 como ator e 1 como produtor (Fences, Melhor Filme)

### 3.12 Liste todos os Oscars que Denzel Washington ganhou (ano, categoria, filme).

```js
db.OSCAR.find(
  { nome_do_indicado: /Denzel Washington/i, vencedor: 1 },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:**

- **1990:** *Actor in a Supporting Role* — *Glory*
- **2002:** *Actor in a Leading Role* — *Training Day*

## Nível 4: Vencedores Históricos

### 4.1 Quem ganhou o primeiro Oscar para Melhor Atriz (ACTRESS)? Em que ano e por qual filme?

```js
db.OSCAR.find(
  { categoria: "ACTRESS", vencedor: 1 },
  { _id: 0, ano_cerimonia: 1, nome_do_indicado: 1, nome_do_filme: 1 }
).sort({ ano_cerimonia: 1 }).limit(1);
```

**Resultado:** Janet Gaynor, em 1928, por 7th Heaven.

### 4.2 Quem ganhou o primeiro Oscar para Melhor Ator (ACTOR)? Em que ano e por qual filme?

```js
db.OSCAR.find(
  { categoria: "ACTOR", vencedor: 1 },
  { _id: 0, ano_cerimonia: 1, nome_do_indicado: 1, nome_do_filme: 1 }
).sort({ ano_cerimonia: 1 }).limit(1);
```

**Resultado:** Emil Jannings, em 1928, por The Last Command.

### 4.3 Quantos vencedores existem ao todo na base de dados?

```js
db.OSCAR.countDocuments({ vencedor: 1 });
```

**Resultado:** 2.522 registros vencedores (2.465 na base original).

### 4.4 Liste todos os filmes que ganharam o Oscar de Melhor Filme (categoria "OUTSTANDING PICTURE" ou "BEST PICTURE").

```js
db.OSCAR.find(
  {
    categoria: { $in: ["OUTSTANDING PICTURE", "BEST PICTURE", "OUTSTANDING PRODUCTION"] },
    vencedor: 1
  },
  { _id: 0, ano_cerimonia: 1, nome_do_filme: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:** Na análise de 2024, a consulta revisada encontrou 96 registros vencedores de Melhor Filme. Lista disponível no banco: 1928 — Wings; 1929 — The Broadway Melody; 1930 — All Quiet on the Western Front; 1931 — Cimarron; 1932 — Grand Hotel; 1933 — Cavalcade; 1935 — It Happened One Night; 1936 — Mutiny on the Bounty; 1937 — The Great Ziegfeld; 1938 — The Life of Emile Zola; 1939 — You Can't Take It with You; 1940 — Gone with the Wind; 1941 — Rebecca; 1942 — How Green Was My Valley; 1943 — Mrs. Miniver; 1944 — Casablanca; 1945 — Going My Way; 1946 — The Lost Weekend; 1947 — The Best Years of Our Lives; 1948 — Gentleman's Agreement; 1949 — Hamlet; 1950 — All the King's Men; 1951 — All about Eve; 1952 — An American in Paris; 1953 — The Greatest Show on Earth; 1954 — From Here to Eternity; 1955 — On the Waterfront; 1956 — Marty; 1957 — Around the World in 80 Days; 1958 — The Bridge on the River Kwai; 1959 — Gigi; 1960 — Ben-Hur; 1961 — The Apartment; 1962 — West Side Story; 1963 — Lawrence of Arabia; 1964 — Tom Jones; 1965 — My Fair Lady; 1966 — The Sound of Music; 1967 — A Man for All Seasons; 1968 — In the Heat of the Night; 1969 — Oliver!; 1970 — Midnight Cowboy; 1971 — Patton; 1972 — The French Connection; 1973 — The Godfather; 1974 — The Sting; 1975 — The Godfather Part II; 1976 — One Flew over the Cuckoo's Nest; 1977 — Rocky; 1978 — Annie Hall; 1979 — The Deer Hunter; 1980 — Kramer vs. Kramer; 1981 — Ordinary People; 1982 — Chariots of Fire; 1983 — Gandhi; 1984 — Terms of Endearment; 1985 — Amadeus; 1986 — Out of Africa; 1987 — Platoon; 1988 — The Last Emperor; 1989 — Rain Man; 1990 — Driving Miss Daisy; 1991 — Dances With Wolves; 1992 — The Silence of the Lambs; 1993 — Unforgiven; 1994 — Schindler's List; 1995 — Forrest Gump; 1996 — Braveheart; 1997 — The English Patient; 1998 — Titanic; 1999 — Shakespeare in Love; 2000 — American Beauty; 2001 — Gladiator; 2002 — A Beautiful Mind; 2003 — Chicago; 2004 — The Lord of the Rings: The Return of the King; 2005 — Million Dollar Baby; 2006 — Crash; 2007 — The Departed; 2008 — No Country for Old Men; 2009 — Slumdog Millionaire; 2010 — The Hurt Locker; 2011 — The King's Speech; 2012 — The Artist; 2013 — Argo; 2014 — 12 Years a Slave; 2015 — Birdman or (The Unexpected Virtue of Ignorance); 2016 — Spotlight; 2017 — Moonlight; 2018 — The Shape of Water; 2019 — Green Book; 2020 — Parasite; 2021 — Nomadland; 2022 — CODA; 2023 — Everything Everywhere All at Once; 2024 — Oppenheimer. Na coleção atualizada, são adicionados Anora (cerimônia de 2025) e One Battle After Another (cerimônia de 2026). Tendo 98 filmes ao todo.

### 4.5 Quantos filmes diferentes já ganharam o Oscar?

```js
db.OSCAR.distinct("nome_do_filme", { vencedor: 1, nome_do_filme: { $ne: "NULL" } }).length;
```

**Resultado:** 1.356 títulos diferentes (1.328 na base original).

## Nível 5: Análise de Indicações

### 5.1 Quais atores/atrizes foram indicados mais de uma vez? Liste o nome e o número de indicações.

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS)/i } },
  { $group: { _id: { $trim: { input: "$nome_do_indicado" } }, indicacoes: { $sum: 1 } } },
  { $match: { indicacoes: { $gt: 1 } } },
  { $sort: { indicacoes: -1, _id: 1 } },
  { $project: { _id: 0, nome: "$_id", indicacoes: 1 } }
]);
```

**Resultado:** Os atores mais indicados foram: Meryl Streep (21); Katharine Hepburn (12); Jack Nicholson (12); Bette Davis (11); Denzel Washington (9); Laurence Olivier (9); Paul Newman (9); Spencer Tracy (9); Al Pacino (9); Marlon Brando (8); Judi Dench (8); Glenn Close (8); Cate Blanchett (8); Robert De Niro (8); Jack Lemmon (8); Geraldine Page (8); Peter O’Toole (8); Greer Garson (7); Richard Burton (7); Ingrid Bergman (7).

### 5.2 Qual ator ou atriz tem o maior número de indicações na história do Oscar?

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS)/i } },
  { $group: { _id: { $trim: { input: "$nome_do_indicado" } }, indicacoes: { $sum: 1 } } },
  { $sort: { indicacoes: -1, _id: 1 } },
  { $group: { _id: "$indicacoes", nomes: { $push: "$_id" } } },
  { $sort: { _id: -1 } },
  { $limit: 1 } { $project: { _id: 0, indicacoes: "$_id", nomes: 1 } }
]);
```

**Resultado:** Meryl Streep, com 21 indicações nas categorias de atuação.

### 5.3 Quais atores foram indicados mais de 3 vezes, mas nunca ganharam?

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS)/i } },
  {
    $group: {
      _id: { $trim: { input: "$nome_do_indicado" } },
      indicacoes: { $sum: 1 },
      vitorias: { $sum: { $toInt: "$vencedor" } }
    }
  },
  { $match: { indicacoes: { $gt: 3 }, vitorias: 0 } },
  { $sort: { indicacoes: -1, _id: 1 } },
  { $project: { _id: 0, nome: "$_id", indicacoes: 1 } }
]);
```

**Resultado:** Os atores indicados mais de 3 vezes são: Peter O’Toole (8); Glenn Close (8); Richard Burton (7); Amy Adams (6); Deborah Kerr (6); Thelma Ritter (6); Michelle Williams (5); Annette Bening (5); Irene Dunne (5); Arthur Kennedy (5); Albert Finney (5); Bradley Cooper (5); Claude Rains (4); Marsha Mason (4); Willem Dafoe (4); Mickey Rooney (4); Agnes Moorehead (4); Ed Harris (4); Saoirse Ronan (4); Edward Norton (4).

### 5.4 Encontre todos os artistas que foram indicados em categorias diferentes (ex: ator e diretor).

```js
db.OSCAR.aggregate([
  { $match: { nome_do_indicado: { $nin: ["NULL", "", null] } } },
  { $group: { _id: "$nome_do_indicado", categorias: { $addToSet: "$categoria" } } },
  { $project: { total_categorias: { $size: "$categorias" }, categorias: 1 } },
  { $match: { total_categorias: { $gt: 1 } } },
  { $sort: { total_categorias: -1, _id: 1 } }
]);
```

**Resultado:** Considerando atuação e direção, 15 artistas: Laurence Olivier, Woody Allen, Clint Eastwood, John Huston, George Clooney, Warren Beatty, Kenneth Branagh, Robert Redford, John Cassavetes, Kevin Costner, Lionel Barrymore, Orson Welles, Roberto Benigni, Steve McQueen, Tim Robbins.

### 5.5 Quantos indicados têm exatamente 1 indicação na história?

```js
db.OSCAR.aggregate([
  { $group: { _id: { $trim: { input: "$nome_do_indicado" } }, n: { $sum: 1 } } },
  { $match: { n: 1 } },
  { $count: "indicados_com_1_indicacao" }
]);
```

**Resultado:** 5.762 nomes com exatamente 1 indicação em qualquer categoria (5.589 na original);

### 5.6 Qual o maior número de indicados em um único ano? Essa é uma pergunta franca.

```js
db.OSCAR.aggregate([
  {
    $group: {
      _id: "$ano_cerimonia",
      registros: { $sum: 1 },
      nomes: { $addToSet: "$nome_do_indicado" }
    }
  },
  { $project: { registros: 1, nomes_distintos: { $size: "$nomes" } } },
  { $sort: { registros: -1 } },
  { $limit: 1 }
]);
```

**Resultado:** 186 registros em 1943.

## Nível 6: Análise de Filmes

### 6.1 A série de filmes Toy Story ganhou Oscars em quais anos?

```js
db.OSCAR.distinct("ano_cerimonia", { nome_do_filme: /^Toy Story/, vencedor: 1 });
```

**Resultado:** Prêmios competitivos: 2011 (Toy Story 3) e 2020 (Toy Story 4). Além disso, John Lasseter recebeu em 1996.

### 6.2 Quantas indicações a franquia Toy Story recebeu no total?

```js
db.OSCAR.countDocuments({ nome_do_filme: /^Toy Story/ });
```

**Resultado:** 11 indicações.

### 6.3 Em quais categorias os filmes Toy Story foram indicados?

```js
db.OSCAR.distinct("categoria", { nome_do_filme: /^Toy Story/ });
```

**Resultado:** ANIMATED FEATURE FILM; BEST PICTURE; MUSIC (Original Musical or Comedy Score); MUSIC (Original Song); SOUND EDITING; WRITING (Adapted Screenplay); WRITING (Screenplay Written Directly for the Screen).

### 6.4 Em qual edição do Oscar o filme "Crash" concorreu?

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: "Crash" } },
  { $group: { _id: { edicao: "$cerimonia", ano: "$ano_cerimonia" } } }
]);
```

**Resultado:** O filme Crash (2004) concorreu na cerimônia de 2006, a 78ª edição.

### 6.5 Quantas indicações o filme "Crash" recebeu?

```js
db.OSCAR.countDocuments({ nome_do_filme: "Crash" });
```

**Resultado:** 6 indicações.

### 6.6 "Crash" ganhou o Oscar de Melhor Filme?

```js
db.OSCAR.find(
  { nome_do_filme: "Crash", categoria: "BEST PICTURE" },
  { _id: 0, categoria: 1, vencedor: 1 }
);
```

**Resultado:** Sim. Crash venceu BEST PICTURE na cerimônia de 2006.

### 6.7 O filme "Central do Brasil" aparece no banco de dados?

```js
db.OSCAR.find(
  { nome_do_filme: { $in: ["Central do Brasil", "Central Station"] } },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_indicado: 1, nome_do_filme: 1, vencedor: 1 }
);
```

**Resultado:** Sim, com o título em inglês: "Central Station" (1999).

### 6.8 Se sim, quantas indicações "Central do Brasil" recebeu?

```js
db.OSCAR.countDocuments({ nome_do_filme: { $in: ["Central do Brasil", "Central Station"] } });
```

**Resultado:** 2 indicações: Atriz (Fernanda Montenegro) e Filme Estrangeiro (Brasil). Não venceu nenhuma.

## Nível 7: Operações de Atualização

### 7.1 No campo "vencedor", altere todos os valores "true" (string) para true (booleano) e "false" (string) para false (booleano).

```js
db.OSCAR_lab.updateMany(
  { vencedor: { $in: ["true", "false", 1, 0] } },
  [{ $set: { vencedor: { $in: ["$vencedor", ["true", 1]] } } }]
);
```

**Resultado:** 11.143 documentos convertidos para booleano. Na base, os valores estavam gravados como 1 e 0.

### 7.2 Inclua no banco 3 filmes que nunca foram nomeados ao Oscar, mas que você acha que merecem. Use dados fictícios, mas realistas.

```js
db.OSCAR_lab.deleteMany({ ficticio: true });
db.OSCAR_lab.insertMany([
  {
    id_registro: 900001,
    ano_filmagem: 2016,
    ano_cerimonia: 2017,
    cerimonia: 89,
    categoria: "ANIMATED FEATURE FILM",
    nome_do_indicado: "Naoko Yamada",
    nome_do_filme: "A Voz do Silêncio",
    vencedor: false,
    ficticio: true
  },
  {
    id_registro: 900002,
    ano_filmagem: 2012,
    ano_cerimonia: 2013,
    cerimonia: 85,
    categoria: "COSTUME DESIGN",
    nome_do_indicado: "Judianna Makovsky",
    nome_do_filme: "The Hunger Games",
    vencedor: false,
    ficticio: true
  },
  {
    id_registro: 900003,
    ano_filmagem: 2015,
    ano_cerimonia: 2016,
    cerimonia: 88,
    categoria: "ACTRESS IN A LEADING ROLE",
    nome_do_indicado: "Regina Casé",
    nome_do_filme: "Que Horas Ela Volta?",
    vencedor: false,
    ficticio: true
  }
]);
```

**Resultado:** 3 documentos incluídos: A Voz do Silêncio, The Hunger games e Que Horas Ela Volta?.

### 7.3 Adicione uma nova categoria chamada "BEST INTERNATIONAL FEATURE FILM" com alguns vencedores recentes (2020-2024).

```js
db.OSCAR_lab.insertMany(
  [
    [900101, 2019, 2020, 92, "South Korea", "Parasite"],
    [900102, 2020, 2021, 93, "Denmark", "Another Round"],
    [900103, 2021, 2022, 94, "Japan", "Drive My Car"],
    [900104, 2022, 2023, 95, "Germany", "All Quiet on the Western Front"],
    [900105, 2023, 2024, 96, "United Kingdom", "The Zone of Interest"]
  ].map(
    ([id_registro, ano_filmagem, ano_cerimonia, cerimonia, nome_do_indicado, nome_do_filme]) => ({
      id_registro,
      ano_filmagem,
      ano_cerimonia,
      cerimonia,
      categoria: "BEST INTERNATIONAL FEATURE FILM",
      nome_do_indicado,
      nome_do_filme,
      vencedor: true
    })
  )
);
```

**Resultado:** 5 vencedores incluídos (cerimônias 2020-2024).

### 7.4 Corrija possíveis erros de digitação nos nomes dos filmes (ex: espaços extras, caracteres especiais desnecessários).

```js
db.OSCAR_lab.updateMany(
  { nome_do_filme: /;$|^\s|\s$|\s{2}/ },
  [
    {
      $set: {
        nome_do_filme: {
          $trim: {
            input: { $replaceAll: { input: "$nome_do_filme", find: " ", replacement: " " } },
            chars: " ;"
          }
        }
      }
    }
  ]
);
```

**Resultado:** 15 documentos corrigidos: 12 títulos terminados em ";" e 3 com espaços duplos.

### 7.5 Remova todos os registros com valor NULL no campo nome_do_filme.

```js
db.OSCAR_lab.deleteMany({ nome_do_filme: { $in: [null, "NULL"] } });
```

**Resultado:** 328 documentos removidos (319 da base original e 9 da carga 2025/2026).

## Nível 8: Análise Temporal

### 8.1 Quantas indicações aconteceram por década? Agrupe por década (1920s, 1930s, etc.) e mostre o total.

```js
db.OSCAR.aggregate([
  {
    $group: {
      _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] },
      indicacoes: { $sum: 1 }
    }
  },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** 1920: 73 | 1930: 711 | 1940: 1501 | 1950: 1188 | 1960: 1195 | 1970: 1056 | 1980: 1060 | 1990: 1113 | 2000: 1120 | 2010: 1250 | 2020: 876 (622 na original)

### 8.2 Em qual década houve o maior número de indicações?

```js
db.OSCAR.aggregate([
  {
    $group: {
      _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] },
      indicacoes: { $sum: 1 }
    }
  },
  { $sort: { indicacoes: -1 } },
  { $limit: 1 }
]);
```

**Resultado:** Década de 1940, com 1.501 indicações.

### 8.3 Como o número de categorias evoluiu ao longo dos anos? Mostre quantas categorias únicas existiam a cada década.

```js
db.OSCAR.aggregate([
  {
    $group: {
      _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] },
      categorias: { $addToSet: "$categoria" }
    }
  },
  { $project: { total_categorias: { $size: "$categorias" } } },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** 1920: 15 | 1930: 27 | 1940: 38 | 1950: 43 | 1960: 40 | 1970: 50 | 1980: 34 | 1990: 31 | 2000: 31 | 2010: 30 | 2020: 33 (31 na original).

### 8.4 Qual foi o ano com o maior número de indicações registradas?

```js
db.OSCAR.aggregate([
  { $group: { _id: "$ano_cerimonia", indicacoes: { $sum: 1 } } },
  { $sort: { indicacoes: -1 } },
  { $limit: 1 }
]);
```

**Resultado:** 1943, com 186 indicações.

### 8.5 Calcule a taxa de crescimento de indicações comparando a primeira década com a última.

```js
db.OSCAR.aggregate([
  {
    $group: {
      _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] },
      total: { $sum: 1 },
      cerimonias: { $addToSet: "$cerimonia" }
    }
  },
  { $project: { total: 1, media: { $divide: ["$total", { $size: "$cerimonias" }] } } },
  { $sort: { _id: 1 } },
  {
    $group: {
      _id: null,
      primeira: { $first: "$_id" },
      total_primeira: { $first: "$total" },
      media_primeira: { $first: "$media" },
      ultima: { $last: "$_id" },
      total_ultima: { $last: "$total" },
      media_ultima: { $last: "$media" }
    }
  },
  {
    $project: {
      _id: 0,
      primeira: 1,
      total_primeira: 1,
      ultima: 1,
      total_ultima: 1,
      crescimento_total_pct: {
        $round: [
          {
            $multiply: [{ $subtract: [{ $divide: ["$total_ultima", "$total_primeira"] }, 1] }, 100]
          },
          1
        ]
      },
      crescimento_media_por_cerimonia_pct: {
        $round: [
          {
            $multiply: [{ $subtract: [{ $divide: ["$media_ultima", "$media_primeira"] }, 1] }, 100]
          },
          1
        ]
      }
    }
  }
]);
**Resultado (com o exercício 1.6): ** as indicações passaram de 73 na década de 1920 para 876 na de 2020, um crescimento de **1.100%**. Na média por cerimônia, o crescimento foi de **242, 9%**. **Resultado (
  sem o exercício 1.6
): ** de 73 para 622 indicações, um crescimento de **752, 1%**. Na média por cerimônia, **240, 8%**.
```

## Nível 9: Questões Históricas e Sociais

### 9.1 Sidney Poitier foi o primeiro ator negro a ser indicado ao Oscar. Em que ano ele foi indicado? Por qual filme?

```js
db.OSCAR.find(
  { nome_do_indicado: "Sidney Poitier" },
  { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ cerimonia: 1 }).limit(1);
```

**Resultado:** 1959, por The Defiant Ones (categoria ACTOR).

### 9.2 Sidney Poitier ganhou o Oscar nessa indicação?

```js
db.OSCAR.find(
  { nome_do_indicado: "Sidney Poitier", categoria: "ACTOR" },
  { _id: 0, ano_cerimonia: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ cerimonia: 1 });
```

**Resultado:** Não. Venceu na indicação seguinte, em 1964, por Lilies of the Field.

### 9.3 Quantos atores/atrizes negros foram indicados na categoria ACTOR ou ACTRESS antes de 1970?

```js
db.OSCAR.aggregate([
  {
    $match: {
      categoria: { $in: ["ACTOR", "ACTRESS"] },
      ano_cerimonia: { $lt: 1970 },
      nome_do_indicado: {
        $in: [
          "Sidney Poitier",
          "Dorothy Dandridge",
          "James Earl Jones",
          "Diana Ross",
          "Cicely Tyson",
          "Ethel Waters"
        ]
      }
    }
  },
  { $group: { _id: "$nome_do_indicado", anos: { $push: "$ano_cerimonia" } } },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** 2 pessoas, 3 indicações: Dorothy Dandridge (1955) e Sidney Poitier (1959, 1964).

### 9.4 Liste todos os filmes dirigidos por mulheres que ganharam algum Oscar.

```js
const DIRIGIDOS_POR_MULHERES = [
  ["The Hurt Locker", 2009, "Kathryn Bigelow"],
  ["Zero Dark Thirty", 2012, "Kathryn Bigelow"],
  ["Nomadland", 2020, "Chloé Zhao"],
  ["Hamnet", 2025, "Chloé Zhao"],
  ["The Piano", 1993, "Jane Campion"],
  ["The Power of the Dog", 2021, "Jane Campion"],
  ["Lost in Translation", 2003, "Sofia Coppola"],
  ["Marie Antoinette", 2006, "Sofia Coppola"],
  ["Children of a Lesser God", 1986, "Randa Haines"],
  ["Yentl", 1983, "Barbra Streisand"],
  ["Boys Don't Cry", 1999, "Kimberly Peirce"],
  ["Monster", 2003, "Patty Jenkins"],
  ["Frida", 2002, "Julie Taymor"],
  ["Little Women", 2019, "Greta Gerwig"],
  ["Barbie", 2023, "Greta Gerwig"],
  ["Selma", 2014, "Ava DuVernay"],
  ["Promising Young Woman", 2020, "Emerald Fennell"],
  ["CODA", 2021, "Sian Heder"],
  ["Women Talking", 2022, "Sarah Polley"],
  ["Anatomy of a Fall", 2023, "Justine Triet"],
  ["Shrek", 2001, "Vicky Jenson (codireção)"],
  ["Brave", 2012, "Brenda Chapman (codireção)"],
  ["Frozen", 2013, "Jennifer Lee (codireção)"],
  ["Encanto", 2021, "Charise Castro Smith (codireção)"],
  ["KPop Demon Hunters", 2025, "Maggie Kang (codireção)"],
  ["Antonia's Line", 1995, "Marleen Gorris"],
  ["Nowhere in Africa", 2002, "Caroline Link"],
  ["In a Better World", 2010, "Susanne Bier"],
  ["Harlan County, U.S.A.", 1976, "Barbara Kopple"],
  ["American Dream", 1990, "Barbara Kopple"],
  ["CitizenFour", 2014, "Laura Poitras"],
  ["Free Solo", 2018, "Elizabeth Chai Vasarhelyi (codireção)"],
  ["American Factory", 2019, "Julia Reichert (codireção)"],
  ["The Elephant Whisperers", 2022, "Kartiki Gonsalves"]
];
db.OSCAR.aggregate([
  {
    $match: {
      vencedor: 1,
      $or: DIRIGIDOS_POR_MULHERES.map(
        ([nome_do_filme, ano_filmagem]) => ({ nome_do_filme, ano_filmagem })
      )
    }
  },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
      oscars: { $sum: 1 },
      categorias: { $push: "$categoria" }
    }
  },
  { $sort: { "_id.ano": 1, "_id.filme": 1 } }
]);
```

**Resultado:** 34 filmes da lista curada venceram ao menos 1 Oscar (48 estatuetas; 32 filmes na base original).

### 9.5 Denzel Washington e Jamie Foxx já concorreram ao Oscar no mesmo ano?

```js
db.OSCAR.aggregate([
  {
    $match: { nome_do_indicado: { $in: ["Denzel Washington", "Jamie Foxx"] }, categoria: /^ACTOR/i }
  },
  { $group: { _id: "$ano_cerimonia", nomes: { $addToSet: "$nome_do_indicado" } } },
  { $match: { "nomes.1": { $exists: true } } },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** Não. Nunca foram indicados em atuação na mesma cerimônia.

### 9.6 Se sim, em qual ano e quem ganhou?

```js
db.OSCAR.find(
  { categoria: "ACTOR", nome_do_indicado: { $in: ["Denzel Washington", "Jamie Foxx"] } },
  { _id: 0, ano_cerimonia: 1, nome_do_indicado: 1, nome_do_filme: 1, vencedor: 1 }
).sort({ ano_cerimonia: 1 });
```

**Resultado:** Foxx concorreu (duas vezes) em 2005 e venceu por Ray; Denzel não concorreu naquele ano.

### 9.7 Encontre casos onde o mesmo filme ganhou Oscar em múltiplas categorias na mesma cerimônia. Mostre o nome do filme e quantas categorias ele venceu.

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" } } },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
      categorias: { $addToSet: "$categoria" }
    }
  },
  { $project: { categorias_vencidas: { $size: "$categorias" } } },
  { $match: { categorias_vencidas: { $gt: 1 } } },
  { $sort: { categorias_vencidas: -1, "_id.ano": 1, "_id.filme": 1 } }
]);
```

**Resultado:** 364 casos (355 na original). Topo: Ben-Hur, Titanic e O Retorno do Rei com 11 categorias; West Side Story 10.

## Nível 10: Análise Avançada

### 10.1 Quais filmes ganharam o Oscar de Melhor Filme ("OUTSTANDING PICTURE" ou "BEST PICTURE") e Melhor Diretor na mesma cerimônia?

```js
db.OSCAR.aggregate([
  {
    $match: {
      vencedor: 1,
      categoria: {
        $in: [
          "OUTSTANDING PICTURE",
          "OUTSTANDING PRODUCTION",
          "OUTSTANDING MOTION PICTURE",
          "BEST MOTION PICTURE",
          "BEST PICTURE",
          "DIRECTING",
          "DIRECTING (Comedy Picture)",
          "DIRECTING (Dramatic Picture)"
        ]
      }
    }
  },
  {
    $group: {
      _id: { ano: "$ano_cerimonia", filme: "$nome_do_filme" },
      premios: {
        $addToSet: {
          $cond: [
            {
              $in: [
                "$categoria",
                ["DIRECTING", "DIRECTING (Comedy Picture)", "DIRECTING (Dramatic Picture)"]
              ]
            },
            "DIRECTING",
            "BEST PICTURE"
          ]
        }
      }
    }
  },
  { $match: { premios: { $size: 2 } } },
  { $sort: { "_id.ano": 1 } }
]);
```

**Resultado:** 71 filmes (69 na original), somando os 5 nomes de Melhor Filme: de All Quiet on the Western Front (1930) a One Battle After Another (2026).

### 10.2 Qual filme recebeu o maior número de indicações em uma única cerimônia?

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: { $ne: "NULL" } } },
  { $group: { _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" }, indicacoes: { $sum: 1 } } },
  { $sort: { indicacoes: -1 } },
  { $limit: 5 }
]);
```

**Resultado:** Sinners (2026), 16 indicações. Na base original: empate com 14 entre All about Eve, Titanic e La La Land.

### 10.3 Qual filme teve a maior taxa de conversão (porcentagem de indicações que viraram vitórias)?

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: { $ne: "NULL" } } },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
      indicacoes: { $sum: 1 },
      vitorias: { $sum: { $toInt: "$vencedor" } }
    }
  },
  { $match: { indicacoes: { $gte: 5 } } },
  {
    $addFields: {
      taxa_pct: { $round: [{ $multiply: [{ $divide: ["$vitorias", "$indicacoes"] }, 100] }, 1] }
    }
  },
  { $sort: { taxa_pct: -1, indicacoes: -1, "_id.ano": 1 } },
  { $limit: 10 }
]);
```

**Resultado:** Empate com 100% entre The Lord of the Rings: The Return of the King (11 de 11), Gigi (9 de 9), The Last Emperor (9 de 9) e It Happened One Night (5 de 5). Considerei apenas filmes com pelo menos 5 indicações.

### 10.4 Encontre atores que foram indicados em anos consecutivos. Liste o nome e os anos.

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS)/ } },
  {
    $group: {
      _id: { nome: "$nome_do_indicado", cerimonia: "$cerimonia" },
      ano: { $first: "$ano_cerimonia" }
    }
  },
  { $sort: { "_id.cerimonia": 1 } },
  {
    $group: {
      _id: "$_id.nome",
      cerimonias: { $addToSet: "$_id.cerimonia" }participacoes: {
        $push: { c: "$_id.cerimonia", ano: "$ano" }
      }
    }
  },
  {
    $project: {
      anos_consecutivos: {
        $filter: {
          input: "$participacoes",
          as: "p",
          cond: {
            $or: [
              { $in: [{ $add: ["$$p.c", 1] }, "$cerimonias"] },
              { $in: [{ $subtract: ["$$p.c", 1] }, "$cerimonias"] }
            ]
          }
        }
      }
    }
  },
  { $match: { "anos_consecutivos.0": { $exists: true } } },
  { $project: { total: { $size: "$anos_consecutivos" }, anos: "$anos_consecutivos.ano" } },
  { $sort: { total: -1, _id: 1 } }
]);
```

**Resultado:** 116 atores e atrizes (114 sem o 1.6). Os primeiros são:

- Meryl Streep: 1979, 1980, 1982, 1983, 1984, 1988, 1989, 1999, 2000, 2009, 2010, 2014, 2015, 2017, 2018
- Bette Davis: 1935, 1936, 1939, 1940, 1941, 1942, 1943

- Judi Dench: 1998, 1999, 2001, 2002, 2006, 2007
- Marlon Brando: 1952, 1953, 1954, 1955, 1973, 1974

### 10.5 Qual a média de indicações por cerimônia ao longo da história?

```js
db.OSCAR.aggregate([
  { $group: { _id: "$cerimonia", indicacoes: { $sum: 1 } } },
  { $group: { _id: null, cerimonias: { $sum: 1 }, media: { $avg: "$indicacoes" } } },
  { $project: { _id: 0, cerimonias: 1, media: { $round: ["$media", 2] } } }
]);
```

**Resultado:** média de 113,7 indicações em 98 cerimônias. Sem o 1.6, 113,43 em 96 cerimônias.

### 10.6 Identifique "surpresas" - indicados em categorias principais (ACTOR, ACTRESS, BEST PICTURE) cujo filme só teve uma indicação.

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: { $ne: "NULL" } } },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano_filmagem: "$ano_filmagem" },
      total: { $sum: 1 },
      indicado: { $first: "$nome_do_indicado" },
      categoria: { $first: "$categoria" },
      ano: { $first: "$ano_cerimonia" },
      vencedor: { $first: "$vencedor" }
    }
  },
  {
    $match: {
      total: 1,
      categoria: {
        $in: [
          "OUTSTANDING PICTURE",
          "OUTSTANDING PRODUCTION",
          "OUTSTANDING MOTION PICTURE",
          "BEST MOTION PICTURE",
          "BEST PICTURE",
          "ACTOR",
          "ACTRESS",
          "ACTOR IN A LEADING ROLE",
          "ACTRESS IN A LEADING ROLE"
        ]
      }
    }
  },
  { $sort: { vencedor: -1, ano: 1, "_id.filme": 1 } }
]);
```

**Resultado:** 178 casos (176 sem o 1.6), dos quais 17 venceram.

## Nível 11: Desafios Complexos

### 11.1 Crie um ranking dos 10 filmes mais premiados da história (que ganharam mais Oscars).

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" } } },
  {
    $group: { _id: { filme: "$nome_do_filme", ano_filmagem: "$ano_filmagem" }, oscars: { $sum: 1 } }
  },
  { $sort: { oscars: -1, "_id.ano_filmagem": 1, "_id.filme": 1 } },
  { $limit: 10 }
]);
```

**Resultado:** Ben-Hur 11, Titanic 11, O Retorno do Rei 11, West Side Story 10, Gigi 9, The Last Emperor 9, The English Patient 9, Gone with the Wind 8, From Here to Eternity 8, On the Waterfront 8. Há mais filmes com 8: o corte no 10º lugar segue o ano e o título.

### 11.2 Crie um ranking dos 10 artistas (atores/diretores) mais indicados da história, independente da categoria.

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS|DIRECTING)/ } },
  {
    $group: {
      _id: "$nome_do_indicado",
      indicacoes: { $sum: 1 },
      vitorias: { $sum: { $toInt: "$vencedor" } }
    }
  },
  { $sort: { indicacoes: -1, _id: 1 } },
  { $limit: 10 }
]);
```

**Resultado:** Streep 21, Nicholson 12, K. Hepburn 12, William Wyler 12, Bette Davis 11, Olivier 10, Scorsese 10, com 9: Pacino, Denzel Washington, Paul Newman (há empates em 9).

### 11.3 Encontre "azarões" - artistas com mais de 5 indicações e 0 vitórias.

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^(ACTOR|ACTRESS|DIRECTING)/ } },
  {
    $group: {
      _id: "$nome_do_indicado",
      indicacoes: { $sum: 1 },
      vitorias: { $sum: { $toInt: "$vencedor" } }
    }
  },
  { $match: { indicacoes: { $gt: 5 }, vitorias: 0 } },
  { $sort: { indicacoes: -1, _id: 1 } }
]);
```

**Resultado:** Glenn Close 8, Peter O'Toole 8, Richard Burton 7, Amy Adams 6, Deborah Kerr 6, Thelma Ritter 6.

### 11.4 Qual categoria tem a maior concentração de vitórias (menos vencedores diferentes ao longo do tempo)?

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1 } },
  {
    $group: {
      _id: "$categoria",
      vitorias: { $sum: 1 },
      vencedores: { $addToSet: "$nome_do_indicado" }
    }
  },
  { $match: { vitorias: { $gte: 20 } } },
  {
    $project: {
      vitorias: 1,
      vencedores_distintos: { $size: "$vencedores" },
      proporcao: { $round: [{ $divide: [{ $size: "$vencedores" }, "$vitorias"] }, 3] }
    }
  },
  { $sort: { proporcao: 1, _id: 1 } },
  { $limit: 5 }
]);
```

**Resultado:** FOREIGN LANGUAGE FILM, com 28 vencedores diferentes em 63 vitórias. Nessa categoria, o indicado é o país. Considerei apenas categorias com pelo menos 20 vitórias.

### 11.5 Calcule a "competitividade" de cada categoria (média de indicados por cerimônia).

```js
db.OSCAR.aggregate([
  { $group: { _id: { categoria: "$categoria", cerimonia: "$cerimonia" }, indicados: { $sum: 1 } } },
  {
    $group: {
      _id: "$_id.categoria",
      cerimonias: { $sum: 1 },
      media_indicados: { $avg: "$indicados" }
    }
  },
  { $project: { cerimonias: 1, media_indicados: { $round: ["$media_indicados", 2] } } },
  { $sort: { media_indicados: -1, _id: 1 } }
]);
```

**Resultado:** Lista de 116 categorias. As maiores médias são DOCUMENTARY (25) e MUSIC (Music Score of a Dramatic Picture) (20), ambas com uma única cerimônia. Entre as categorias com 40 ou mais cerimônias, BEST PICTURE lidera com 6,11 (5,98 sem o 1.6).

### 11.6 Encontre filmes que foram indicados em uma categoria em um ano e ganharam em outra categoria em outro ano.

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: { $ne: "NULL" } } },
  {
    $group: {
      _id: "$nome_do_filme",
      registros: {
        $push: { c: "$cerimonia", ano: "$ano_cerimonia", cat: "$categoria", v: "$vencedor" }
      }
    }
  },
  {
    $project: {
      casos: {
        $filter: {
          input: "$registros",
          as: "g",
          cond: {
            $and: [
              { $eq: ["$$g.v", 1] },
              {
                $gt: [
                  {
                    $size: {
                      $filter: {
                        input: "$registros",
                        as: "o",
                        cond: {
                          $and: [
                            { $ne: ["$$o.cat", "$$g.cat"] },
                            { $ne: ["$$o.c", "$$g.c"] },
                            { $lte: [{ $abs: { $subtract: ["$$o.c", "$$g.c"] } }, 2] }
                          ]
                        }
                      }
                    }
                  },
                  0
                ]
              }
            ]
          }
        }
      },
      registros: 1
    }
  },
  { $match: { "casos.0": { $exists: true } } },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** 6 filmes: Amarcord, Day for Night, Investigation of a Citizen above Suspicion, Sundays and Cybele, The Shop on Main Street e Through a Glass Darkly.

## Nível 12: Casos Práticos

### 12.1 Liste os 20 filmes mais premiados do Oscar para sua mostra.

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" } } },
  {
    $group: { _id: { filme: "$nome_do_filme", ano_filmagem: "$ano_filmagem" }, oscars: { $sum: 1 } }
  },
  { $sort: { oscars: -1, "_id.ano_filmagem": 1, "_id.filme": 1 } },
  { $limit: 20 }
]);
```

**Resultado:** 11: Ben-Hur, Titanic, O Retorno do Rei | 10: West Side Story | 9: Gigi, The Last Emperor, The English Patient | 8: Gone with the Wind, From Here to Eternity, On the Waterfront, My Fair Lady, Cabaret, Gandhi, Amadeus, Slumdog Millionaire | 7: Going My Way, The Best Years of Our Lives, The Bridge on the River Kwai,Lawrence of Arabia, Patton (há outros com 7).

### 12.2 Selecione 5 filmes de cada década (1930s até 2020s) que ganharam pelo menos um Oscar.

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" }, ano_cerimonia: { $gte: 1930 } } },
  { $group: { _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" }, oscars: { $sum: 1 } } },
  { $sort: { oscars: -1, "_id.ano": 1, "_id.filme": 1 } },
  {
    $group: {
      _id: { $multiply: [{ $floor: { $divide: ["$_id.ano", 10] } }, 10] },
      filmes: { $push: { filme: "$_id.filme", ano: "$_id.ano", oscars: "$oscars" } }
    }
  },
  { $project: { filmes: { $slice: ["$filmes", 5] } } },
  { $sort: { _id: 1 } }
]);
```

**Resultado:** O primeiro de cada década: It Happened One Night (30s), Gone with the Wind (40s), Gigi (50s), Ben-Hur (60s), Cabaret (70s), The Last Emperor (80s), Titanic (90s), O Retorno do Rei (2000s), Gravity (2010s), Everything Everywhere All at Once (2020s). A query traz os 5 de cada uma.

### 12.3 Crie uma lista de "clássicos esquecidos" - filmes que ganharam Oscars, mas são de mais de 50 anos atrás.

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" }, ano_cerimonia: { $lt: 1976 } } },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
      oscars: { $sum: 1 },
      categoria: { $first: "$categoria" }
    }
  },
  { $match: { oscars: 1 } },
  { $sort: { "_id.ano": 1, "_id.filme": 1 } }
]);
```

**Resultado:** 491 filmes com um único Oscar antes de 1976, como The Last Command, Underworld e Coquette.

### 12.4 Identifique os 5 momentos mais importantes (cerimônias com mais premiações históricas).

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1 } },
  { $group: { _id: { edicao: "$cerimonia", ano: "$ano_cerimonia" }, premios: { $sum: 1 } } },
  { $sort: { premios: -1, "_id.edicao": 1 } },
  { $limit: 5 }
]);
```

**Resultado:** Por volume de prêmios: 25ª (1953) e 27ª (1955) com 33; 21ª (1949) e 22ª (1950) com 32; 26ª (1954) com 31.

### 12.5 Liste todos os "primeiros" históricos (primeira mulher a ganhar melhor direção, primeiro ator negro, etc.) - use sua criatividade para encontrar esses marcos.

```js
const marco = (filtro) => [
  { $match: filtro },
  { $sort: { cerimonia: 1 } },
  { $limit: 1 },
  {
    $project: {
      _id: 0,
      ano: "$ano_cerimonia",
      nome: "$nome_do_indicado",
      filme: "$nome_do_filme",
      categoria: 1
    }
  }
];
db.OSCAR.aggregate([
  {
    $facet: {
      primeiro_oscar_de_atuacao_para_uma_pessoa_negra: marco({
        vencedor: 1,
        categoria: /^(ACTOR|ACTRESS)/,
        nome_do_indicado: { $in: ["Hattie McDaniel", "Sidney Poitier", "Louis Gossett, Jr."] }
      }),
      primeiro_homem_negro_melhor_ator: marco({
        vencedor: 1,
        categoria: "ACTOR",
        nome_do_indicado: "Sidney Poitier"
      }),
      primeira_mulher_negra_melhor_atriz: marco({
        vencedor: 1,
        categoria: "ACTRESS IN A LEADING ROLE",
        nome_do_indicado: "Halle Berry"
      }),
      primeira_mulher_melhor_direcao: marco({
        vencedor: 1,
        categoria: "DIRECTING",
        nome_do_indicado: { $in: ["Kathryn Bigelow", "Chloé Zhao", "Jane Campion"] }
      }),
      primeira_animacao_indicada_melhor_filme: marco({
        categoria: "BEST PICTURE",
        nome_do_filme: "Beauty and the Beast"
      }),
      primeiro_vencedor_melhor_animacao: marco({ vencedor: 1, categoria: "ANIMATED FEATURE FILM" }),
      primeira_sequencia_melhor_filme: marco({
        vencedor: 1,
        categoria: "BEST PICTURE",
        nome_do_filme: "The Godfather Part II"
      }),
      primeiro_melhor_filme_em_lingua_nao_inglesa: marco({
        vencedor: 1,
        categoria: "BEST PICTURE",
        nome_do_filme: "Parasite"
      }),
      primeiro_oscar_de_elenco: marco({ vencedor: 1, categoria: "CASTING" })
    }
  }
]);
```

**Resultado:**

- 1940 Hattie McDaniel, 1º Oscar de atuação para uma pessoa negra
- 1964 Sidney Poitier, 1º homem negro Melhor Ator

- 1975 The Godfather Part II, 1ª sequência a vencer Melhor Filme
- 1992 Beauty and the Beast, 1ª animação indicada a Melhor Filme

- 2002 Shrek, 1º Oscar de animação; Halle Berry, 1ª mulher negra Melhor Atriz
- 2010 Kathryn Bigelow, 1ª mulher Melhor Direção

- 2020 Parasite, 1º Melhor Filme em língua não inglesa
- 2026 Cassandra Kulukundis, 1º Oscar de elenco

### 12.6 Encontre casos de "injustiça" - filmes/atores muito indicados, mas que nunca ganharam.

```js
db.OSCAR.aggregate([
  {
    $facet: {
      filmes: [
        { $match: { nome_do_filme: { $ne: "NULL" } } },
        {
          $group: {
            _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
            indicacoes: { $sum: 1 },
            vitorias: { $sum: { $toInt: "$vencedor" } }
          }
        },
        { $match: { vitorias: 0 } },
        { $sort: { indicacoes: -1, "_id.ano": 1 } },
        { $limit: 5 }
      ],
      atores: [
        { $match: { categoria: /^(ACTOR|ACTRESS)/ } },
        {
          $group: {
            _id: "$nome_do_indicado",
            indicacoes: { $sum: 1 },
            vitorias: { $sum: { $toInt: "$vencedor" } }
          }
        },
        { $match: { vitorias: 0 } },
        { $sort: { indicacoes: -1, _id: 1 } },
        { $limit: 5 }
      ]
    }
  }
]);
```

**Resultado:** Filmes: The Turning Point 11/0, The Color Purple 11/0; com 10/0: Gangs of New York, True Grit, American Hustle. Atores: Glenn Close 8, O'Toole 8, Burton 7, Amy Adams 6, Deborah Kerr 6.

### 12.7 Qual a probabilidade histórica de um filme indicado em 10 categorias ganhar Melhor Filme?

```js
db.OSCAR.aggregate([
  { $match: { nome_do_filme: { $ne: "NULL" } } },
  {
    $group: {
      _id: { filme: "$nome_do_filme", ano: "$ano_cerimonia" },
      indicacoes: { $sum: 1 },
      ganhou: {
        $max: {
          $cond: [
            {
              $and: [
                {
                  $in: [
                    "$categoria",
                    [
                      "OUTSTANDING PICTURE",
                      "OUTSTANDING PRODUCTION",
                      "OUTSTANDING MOTION PICTURE",
                      "BEST MOTION PICTURE",
                      "BEST PICTURE"
                    ]
                  ]
                },
                { $eq: ["$vencedor", 1] }
              ]
            },
            1,
            0
          ]
        }
      }
    }
  },
  { $match: { indicacoes: 10 } },
  { $group: { _id: null, filmes: { $sum: 1 }, melhor_filme: { $sum: "$ganhou" } } },
  {
    $project: {
      _id: 0,
      filmes: 1,
      melhor_filme: 1,
      probabilidade_pct: {
        $round: [{ $multiply: [{ $divide: ["$melhor_filme", "$filmes"] }, 100] }, 1]
      }
    }
  }
]);
```

**Resultado:** 28,3%: 13 de 46 filmes com exatamente 10 indicações (29,5% na original, 13 de 44).

### 12.8 Atores que ganharam Melhor Ator tendem a ter quantas indicações antes da primeira vitória?

```js
db.OSCAR.aggregate([
  { $match: { categoria: /^ACTOR/ } },
  {
    $group: {
      _id: "$nome_do_indicado",
      todas: { $push: "$cerimonia" },
      vitorias_principal: {
        $push: {
          $cond: [
            {
              $and: [
                { $in: ["$categoria", ["ACTOR", "ACTOR IN A LEADING ROLE"]] },
                { $eq: ["$vencedor", 1] }
              ]
            },
            "$cerimonia",
            null
          ]
        }
      }
    }
  },
  { $addFields: { primeira: { $min: "$vitorias_principal" } } },
  { $match: { primeira: { $ne: null } } },
  {
    $addFields: {
      antes: {
        $size: { $filter: { input: "$todas", as: "c", cond: { $lt: ["$$c", "$primeira"] } } }
      }
    }
  },
  {
    $group: {
      _id: null,
      vencedores: { $sum: 1 },
      media_indicacoes_antes: { $avg: "$antes" },
      venceram_na_primeira: { $sum: { $cond: [{ $eq: ["$antes", 0] }, 1, 0] } }
    }
  },
  {
    $project: {
      _id: 0,
      vencedores: 1,
      venceram_na_primeira: 1,
      media_indicacoes_antes: { $round: ["$media_indicacoes_antes", 2] }
    }
  }
]);
```

**Resultado:** Média de 1,09 indicação em atuação antes da 1ª vitória como ator principal; 42 dos 88 venceram sem indicação anterior (1,10 e 41 de 87 na original). Indicações na mesma cerimônia não contam

### 12.9 Qual categoria tem os vencedores mais "previsíveis" (mesmo artista/filme ganha múltiplas vezes)?

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, nome_do_indicado: { $ne: "NULL" } } },
  { $group: { _id: { categoria: "$categoria", nome: "$nome_do_indicado" }, n: { $sum: 1 } } },
  {
    $group: {
      _id: "$_id.categoria",
      vitorias: { $sum: "$n" },
      de_repetentes: { $sum: { $cond: [{ $gt: ["$n", 1] }, "$n", 0] } }
    }
  },
  { $match: { vitorias: { $gte: 20 } } },
  {
    $project: {
      vitorias: 1,
      de_repetentes: 1,
      repeticao_pct: {
        $round: [{ $multiply: [{ $divide: ["$de_repetentes", "$vitorias"] }, 100] }, 1]
      }
    }
  },
  { $sort: { repeticao_pct: -1, _id: 1 } },
  { $limit: 5 }
]);
```

**Resultado:** FOREIGN LANGUAGE FILM: 77,8% das vitórias foram para países que venceram mais de uma vez; seguem SHORT SUBJECT (Two-reel) 71,4% e SHORT SUBJECT (Cartoon) 69,2%.

## Nível 13: Questões Criativas

### 13.1 Encontre todos os filmes cujo nome começa com "The" e ganharam pelo menos um Oscar.

```js
db.OSCAR.distinct("nome_do_filme", { nome_do_filme: /^The /, vencedor: 1 });
```

**Resultado:** 327 títulos (322 na original).

### 13.2 Liste todos os indicados cujo nome contém um sobrenome composto (ex: "Mary-Louise Parker").

```js
db.OSCAR.distinct(
  "nome_do_indicado",
  { categoria: /^(ACTOR|ACTRESS|DIRECTING)/, nome_do_indicado: /[A-Za-zÀ-ÿ]-[A-ZÀ-Þ]/ }
);
```

**Resultado:** 10 nomes com hífen: Ann-Margret, Armin Mueller-Stahl, Catherine Zeta-Jones, Costa-Gavras, Daniel Day-Lewis, Keisha Castle-Hughes, Kodi Smit-McPhee, Marianne Jean-Baptiste, Marie-Christine Barrault, Yuh-Jung Youn**.**

### 13.3 Encontre todas as cerimônias onde houve empate (múltiplos vencedores na mesma categoria no mesmo ano).

```js
db.OSCAR.aggregate([
  { $match: { vencedor: 1, categoria: { $not: /AWARD/ } } },
  {
    $group: {
      _id: { ano: "$ano_cerimonia", categoria: "$categoria" },
      vencedores: { $sum: 1 },
      quem: { $push: { nome: "$nome_do_indicado", filme: "$nome_do_filme" } }
    }
  },
  { $match: { vencedores: { $gt: 1 } } },
  { $sort: { "_id.ano": 1, "_id.categoria": 1 } }
]);
```

**Resultado:** 10 grupos (9 na original). Empates de fato: 1932 Ator; 1950 Doc. curta; 1969 Atriz; 1987 Doc. longa; 1995 Curta live action; 2013 Edição de som; 2026 Curta live action. Os outros 3 são premiações múltiplas ou compartilhadas: 1928 Fotografia, 1933 Assistente de direção, 1943 Documentário.

### 13.4 Crie uma query que simule uma "loteria" - selecione 5 filmes aleatórios que ganharam Melhor Filme.

```js
db.OSCAR.aggregate([
  {
    $match: {
      categoria: {
        $in: [
          "OUTSTANDING PICTURE",
          "OUTSTANDING PRODUCTION",
          "OUTSTANDING MOTION PICTURE",
          "BEST MOTION PICTURE",
          "BEST PICTURE"
        ]
      },
      vencedor: 1
    }
  },
  { $sample: { size: 5 } },
  { $project: { _id: 0, nome_do_filme: 1, ano_cerimonia: 1 } }
]);
```

**Resultado:** Os filmes sorteados foram: Going My Way, Patton, Hamlet, Wings e Titanic.

### 13.5 Encontre padrões nos nomes dos filmes vencedores (ex: quantos têm uma palavra só, duas palavras, etc.).

**Resultado:** Filmes vencedores por nº de palavras: 1 palavra: 256 filmes, 2 palavras: 342 filmes, 3 palavras: 361 filmes, 4 palavras: 181 filmes, 5 palavras: 113 filmes, 6 palavras: 53 filmes, 7 ou mais palavras: 50 filmes. O mais comum são 3 palavras.

**Desafio Final: Dashboard Completo**

### 14.1 Crie UMA ÚNICA query de agregação que retorne um dashboard executivo com:

- **Total de indicações**
- **Total de cerimônias**
- **Total de vencedores**
- **Categoria com mais indicações**
- **Filme mais premiado**
- **Ator/atriz mais indicado(a)**
- **Década com mais premiações**
- **Número de categorias únicas**
**Resposta:** Indicações 11.143, Cerimônias 98, Registros vencedores 2.522, Categoria líder DIRECTING (479), Filmes mais premiados (11): Ben-Hur, Titanic, O Retorno do Rei , Mais indicada: Meryl Streep (21), Década com mais premiações: 1950 (295), Categorias únicas: 116.
Base original: 10.889 | 96 | 2.465 | DIRECTING (469) | 115 categorias.
```js
db.OSCAR.aggregate([
  {
    $facet: {
      total_indicacoes: [{ $count: "n" }],
      total_cerimonias: [{ $group: { _id: "$cerimonia" } }, { $count: "n" }],
      total_vencedores: [{ $match: { vencedor: 1 } }, { $count: "n" }],
      categoria_top: [
        { $group: { _id: "$categoria", n: { $sum: 1 } } },
        { $sort: { n: -1 } },
        { $limit: 1 }
      ],
      filmes_mais_premiados: [
        { $match: { vencedor: 1, nome_do_filme: { $ne: "NULL" } } },
        {
          $group: {
            _id: { filme: "$nome_do_filme", ano_filmagem: "$ano_filmagem" },
            n: { $sum: 1 }
          }
        },
        { $sort: { "_id.ano_filmagem": 1 } },
        { $group: { _id: "$n", filmes: { $push: "$_id.filme" } } },
        { $sort: { _id: -1 } },
        { $limit: 1 }
      ],
      artista_mais_indicado: [
        { $match: { categoria: /^(ACTOR|ACTRESS)/ } },
        { $group: { _id: "$nome_do_indicado", n: { $sum: 1 } } },
        { $sort: { n: -1 } },
        { $limit: 1 }
      ],
      decada_mais_premiacoes: [
        { $match: { vencedor: 1 } },
        {
          $group: {
            _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] },
            n: { $sum: 1 }
          }
        },
        { $sort: { n: -1 } },
        { $limit: 1 }
      ],
      categorias_unicas: [{ $group: { _id: "$categoria" } }, { $count: "n" }]
    }
  },
  {
    $project: {
      total_indicacoes: { $first: "$total_indicacoes.n" },
      total_cerimonias: { $first: "$total_cerimonias.n" },
      total_vencedores: { $first: "$total_vencedores.n" },
      categoria_com_mais_indicacoes: { $first: "$categoria_top" },
      filme_mais_premiado: { $first: "$filmes_mais_premiados" },
      artista_mais_indicado: { $first: "$artista_mais_indicado" },
      decada_com_mais_premiacoes: { $first: "$decada_mais_premiacoes" },
      categorias_unicas: { $first: "$categorias_unicas.n" }
    }
  }
]);
```
