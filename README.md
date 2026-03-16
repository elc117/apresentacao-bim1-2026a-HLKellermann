# apresentacao-bim1-2026a-HLKellermann - Haskell
<h1>FUNÇÕES DE ALTA ORDEM E FUNÇÕES LAMBDA</h1>

<h2>TEORIA</h2>
<h4>ALTA ORDEM (HIGHER ORDER)</h4>
<ul>
  <li>Em Haskell:</li>
  <li>Outra linguagem:</li>
</ul>
  
<h4>LAMBDA</h4>
<ul>
  <li>Em Haskell:</li>
  <li>Outra linguagem:</li>
</ul>

<h2>PRÁTICA - EXERCÍCIOS DA AULA 03</h2>
<ul>
  <li><b>EXERCÍCIO 1</b></li>
  <ul>
  <li><b>"2. Crie uma função `onlyVowels :: String -> String` que receba uma string e retorne outra contendo somente suas vogais."</b></li>

  ```haskell
  --funcao auxiliar (exerc. 8 de MyFunctions1.hs)
  isVowel :: Char -> Bool
  isVowel c = c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u'  --poderia ser feito usando guards também

  --retorna apenas as vogais
  onlyVowels :: String -> String
  onlyVowels str = filter isVowel str
  ```
  
  <li><b>Usando função Lambda:</b></li>

  ```haskell
  onlyVowels :: String -> String
  onlyVowels str = filter (\c -> elem c "aeiouAEIOU") str

  --mesmo principio do exerc. 10 de MyFunctions1.hs:  isVowel2 c = elem c "aeiouAEIOU"
  ```
  </ul>

  
  
  <li><b>EXERCÍCIO 2</b></li>
  <ul>
  <li><b>"4. Crie uma função `onlyLongWords :: [String] -> [String]` que receba uma lista de strings e retorne somente as strings longas."</b></li>
  
  ```haskell
  --funcao auxiliar (exemplo em Main.hs)
  isLongWord :: String -> Bool
  isLongWord s = length s > 10

  --retorna apenas as longas
  onlyLongWords :: [String] -> [String]
  onlyLongWords strs = filter isLongWord strs
  ```

  <li><b>Usando função Lambda:</b></li>

  ```haskell
  onlyLongWords strs = filter (\s -> length s > 10) strs
  ```
  </ul>
  
  <li><b>EXERCÍCIO 3</b></li>
  <ul>
  <li><b>"7. Crie uma função `countSpaces` que receba uma string e retorne o número de espaços nela contidos."</b><br>
    
  ```haskell
  --funcao auxiliar
  espaco :: Char -> Bool
  espaco c = c == ' '

  --retorna numero de espacos
  countSpaces :: String -> Int
  countSpaces str = length (filter espaco str)
  ```
  
  <li><b>Usando função Lambda:</b></li>
  
  ```haskell
  countSpaces :: String -> Int
  countSpaces str = length (filter (\c -> c == ' ') str)  --ou ainda: (== ' ')
  ```
  </ul> 
</ul>

<h2>FONTES</h2>
