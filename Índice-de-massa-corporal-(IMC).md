Welcome to the IMC wiki!


De acordo com Bertol, Dutra e Nohama (2013), o Índice de Massa Corporal (IMC) é uma medida utilizada pela Organização Mundial de Saúde (OMS) como indicador da gordura corporal de um indivíduo. Este índice foi criado pelo cientista belga Lambert Adolphe Jacques Quételet no fim do século XIX. Trata-se de um método fácil e rápido para verificar se uma pessoa tem massa baixa, normal ou encontra-se na condição de sobrepeso, aplicando-se a fórmula: IMC = peso/altura^2. 

Em Python, o código pode ser feito da seguinte maneira: 

**Solicitação de valores:** 

`nome=str(input('qual é seu nome?')) `
`peso=float(input('qual é seu peso:')) `
`altura=float(input('qual é seu peso:'))` 

**Cálculo do IMC de acordo com os valores fornecidos pelo usuário:**
 
`imc=(peso/(altura**2)) print("seu imc é:",imc) `

**Classificação do IMC:** 

`print("muito abaixo do peso", imc<17) `

`print("abaixo do peso", imc >=17 and imc<=18.5) `

`print('peso dentro do normal',imc>18.5 and imc<=25) `

`print('acima do peso normal',imc>25 and imc<=30) `

`print('muito acima do peso', imc>30)`

**Example:**

qual é seu nome? Mari 

qual é seu peso: 62 

qual é seu peso: 1.54
 
seu imc é: 26.14268848035082
 
muito abaixo do peso False 

abaixo do peso False 

peso dentro do normal False 

acima do peso normal True 

muito acima do peso False


**FIM! Obrigado pela visita!**