Welcome to the IMC wiki!
nome=str(input('qual é seu nome?')) 
peso=float(input('qual é seu peso:')) 
altura=float(input('qual é seu peso:')) 
imc=(peso/(altura**2)) print("seu imc é:",imc) 
print("muito abaixo do peso", imc<17) 
print("abaixo do peso", imc >=17 and imc<=18.5) 
print('peso dentro do normal',imc>18.5 and imc<=25) 
print('acima do peso normal',imc>25 and imc<=30) 
print('muito acima do peso', imc>30)

example:
qual é seu nome?mari 
qual é seu peso:62 
qual é seu peso:1.54 
seu imc é: 26.14268848035082 
muito abaixo do peso False 
abaixo do peso False 
peso dentro do normal False 
acima do peso normal True 
muito acima do peso False