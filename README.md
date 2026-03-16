# apresentacao-bim1-2026a-HLKellermann - Haskell<br>FUNÇÕES DE ALTA ORDEM E FUNÇÕES LAMBDA

<h2>TEORIA</h2>
<h4>ALTA ORDEM (HIGHER ORDER)</h4><br>
<ul>
  <li><b>Definição</b></li>
  São aquelas funções que trabalham com outras funções:
  <ul>
    <li>-Recebem uma ou mais funções, parâmetros;</li>
    <li>-Podem retornar outra função;</li>
    <li>-Abstrai um comportamento comum em um lugar só, torna genérico;</li>
    <li>-Muito úteis pois são reutilizáveis e simplificam o código;</li>
    <li>-Muito utilizadas para manipular listas.</li>
  </ul>
  
  <br><li><b>Funções mais conhecidas</b></li>
  <ul>
  <li><b>map:</b> recebe uma função e uma lista, aplica a função a cada elemento da lista e retorna uma nova lista "atualizada" conforme a função.</li>
  
  ```haskell
  --definicao de map:
  map :: (a -> b) -> [a] -> [b]  
  map _ [] = []  
  map f (x:xs) = f x : map f xs 
  ```
  ```haskell
  --exemplos usando map:
  ghci> map (+3) [1,5,3,1,6]  
  [4,8,6,4,9]

  ghci> map (++ "!") ["BIFF", "BANG", "POW"]  
  ["BIFF!","BANG!","POW!"]

  ghci> map (replicate 3) [3..6]  
  [[3,3,3],[4,4,4],[5,5,5],[6,6,6]]

  ghci> map (map (^2)) [[1,2],[3,4,5,6],[7,8]]  
  [[1,4],[9,16,25,36],[49,64]]

  ghci> map fst [(1,2),(3,5),(6,3),(2,6),(2,5)]  
  [1,3,6,2,2]
  ```
    
  <li><b>filter:</b> recebe um predicado e uma lista, retorna uma nova lista com os elementos que satisfazem o predicado.</li>
  
  ```haskell
  --definicao de filter:
  filter :: (a -> Bool) -> [a] -> [a]  
  filter _ [] = []  
  filter p (x:xs)  
    | p x       = x : filter p xs  
    | otherwise = filter p xs  
  ```
  ```haskell
  --exemplos usando filter:
  ghci> filter (>3) [1,5,3,2,1,6,4,3,2,1]  
  [5,6,4]

  ghci> filter (==3) [1,2,3,4,5,3,6,12,3,10]  
  [3,3,3]

  ghci> filter even [1..10]  
  [2,4,6,8,10]   
  ```
  </ul>

  <li>Higher Order em Python:</li>
  
  ```python
  #funcao map

  pot2 = list(map(lambda x: x ** 2,[1,2,3,4]))
  print(pot2)
  #saida:
  [1, 4, 9, 16]

  print(list(map(lambda x: x + 3, [1,5,3,1,6])))
  #saida:
  [4, 8, 6, 4, 9]

  #funcao filter
  print(list(filter(lambda x: x == 3, [1,2,3,4,5,3,6,12,3,10])))
  #saida:
  [3, 3, 3,]
  ```
  
</ul>    
  
  (Outras funções de Alta Ordem e demais podem ser achadas nos links ao final do readme)</li>
  
<br><h4>LAMBDA</h4>
<ul>
  <li><b>Definição</b></li>
  São funções sem nome/anônimas:
  <ul>
    <li>Normalmente é uma operação simples, rápida;</li>
    <li>Usa-se apenas naquele momento, não será mais usado após;</li>
    <li>Passada para as funções de Alta Ordem.</li>
  </ul>
  <br><li><b>Exemplo em Haskell e Python</b></li>
  
  ```haskell
  --haskell
  ghci> zipWith (\a b -> (a * 30 + 3) / b) [5,4,3,2,1] [1,2,3,4,5]  
  [153.0,61.5,31.0,15.75,6.6]
  ```
  ```python
  #python
  result = [(a * 30 + 3) / b for a, b in zip([5,4,3,2,1], [1,2,3,4,5])]
  print(result)
  [153.0, 61.5, 31.0, 15.75, 6.6]
  ```

  <li>obs:</li>
  
  ```haskell
  --as duas abaixo sao iguais por conta do curry padrao feito nas funcoes:
  addThree :: (Num a) => a -> a -> a -> a  
  addThree x y z = x + y + z

  addThree :: (Num a) => a -> a -> a -> a  
  addThree = \x -> \y -> \z -> x + y + z  

  ```
</ul>

<br><h2>PRÁTICA - EXERCÍCIOS DA AULA 03</h2>
<ul>
  <br><li><b>EXERCÍCIO 1</b></li>
  <ul>
  <li><b>"2. Crie uma função `onlyVowels :: String -> String` que receba uma string e retorne outra contendo somente suas vogais."</b></li>

  ```haskell
  --funcao auxiliar (exerc. 8 de MyFunctions1.hs)
  isVowel :: Char -> Bool
  isVowel c = c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u'  --pode-se fazer com guards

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

  <br>![exerc1](https://github.com/user-attachments/assets/d3178b46-6a24-4456-a662-632dfe476f43)
  
  <br><li><b>EXERCÍCIO 2</b></li>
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

  <br>![exerc2](https://github.com/user-attachments/assets/f144a7d9-9187-4311-bc2e-dd4e27bd6c4e)
  
  <br><li><b>EXERCÍCIO 3</b></li>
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

  <br>![exerc3](https://github.com/user-attachments/assets/5a0d6ead-8268-48a2-be7d-bdf848ad83c3)
  
</ul>

<h2>FONTES</h2>

Github da Disciplina:
<br>Aula 03  -  https://liascript.github.io/course/?https://raw.githubusercontent.com/AndreaInfUFSM/elc117-2026a/main/classes/03/README.md#1
<br>Aula 04  -  https://liascript.github.io/course/?https://raw.githubusercontent.com/AndreaInfUFSM/elc117-2026a/main/classes/04/README.md#1
<br>Prelude cheat sheet  -  https://datateknik-lth.github.io/courses/EDAN40-functional/edan40-prelude-cheat-sheet.pdf

Sites:
<br>Wiki Haskell  -  https://wiki.haskell.org/Higher_order_function
<br>Wikipedia  -  https://en.wikipedia.org/wiki/Higher-order_function
<br>Learn You a Haskell  -  https://learnyouahaskell.github.io/higher-order-functions.html
<br>DevTut: https://devtut.github.io/haskell/higher-order-functions.html#basics-of-higher-order-functions
<br>Exemplos na linguagem Python  -  https://www.geeksforgeeks.org/python/higher-order-functions-in-python/
<br>Data.List  -  https://www.haskell.org/onlinereport/haskell2010/haskellch20.html
<br>A Tour of the Haskell Prelude  -  https://www.cse.chalmers.se/edu/course.2016/TDA555/tourofprelude.html
