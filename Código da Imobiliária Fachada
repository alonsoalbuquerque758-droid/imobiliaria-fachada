# imobiliaria-fachada
Trabalho da AV2 de CODING

print("INÍCIO — Usuário entra no site")

# Página Inicial (Menu, Busca e Imóveis em Destaque)
print("\n--- PÁGINA INICIAL ---")
print("Menu | Busca | Imóveis em Destaque | Contato")

# Escolher o que deseja: comprar ou alugar
print("\nO que você deseja?")
print("1 - Comprar um imóvel")
print("2 - Alugar um imóvel")
opcao_desejo = int(input("Digite o número da sua escolha: "))

if opcao_desejo == 1:
    negocio = "Comprar"
else:
    negocio = "Alugar"

print("Você escolheu:", negocio)

# Tipos de imóveis: Casa, Apartamento, Terreno, Loja
print("\n--- TIPOS DE IMÓVEIS ---")
print("Opções disponíveis: Casa, Apartamento, Terreno, Loja")
tipo_imovel = input("Digite o tipo de imóvel desejado: ")

# Pesquisar por cidade e bairro
print("\n--- PESQUISA DE LOCALIZAÇÃO ---")
cidade = input("Digite a cidade: ")
bairro = input("Digite o bairro: ")

# Escolher filtros (preço, quartos, banheiros, vagas)
print("\n--- FILTROS ---")
preco_maximo = float(input("Digite o preço máximo (R$): "))
quartos = int(input("Quantidade de quartos: "))
banheiros = int(input("Quantidade de banheiros: "))
vagas = int(input("Quantidade de vagas na garagem: "))

# Resumo da etapa para passar para o próximo
print("\n=== DADOS DA SUA BUSCA REGISTRADOS ===")
print("Negócio:", negocio)
print("Tipo:", tipo_imovel)
print("Local:", bairro, "-", cidade)
print("Filtros: Até R$", preco_maximo, "| Quartos:", quartos, "| Banheiros:", banheiros, "| Vagas:", vagas)

print("MEIO - resultados de pesquisa do usuario")

# verificar se o site encontrou imoveis
print("\n=== RESULTADOS DE BUSCA ===")


quantidade_de_imoveis = int(input("Digite a quantidade de imoveis encontrados: "))

if quantidade_de_imoveis >= 1:

    print("\nforam encontrados" , quantidade_de_imoveis, "imoveis! ")
    print("clique aqui para ver lista de imoveis encontrados \n")

    print("qual o tamanho do imovel? ")
    print("1 - grande ")
    print("2 - pequeno ")
    tamanho = input("Digite o numero de acordo com tamanho escolhido ")

    if tamanho == "1":
       tamanho = "grande"
    else:
        tamanho = "pequeno"

    # abrir pagina de detalhes
    print("\n=== DETALHES DO IMOVEL === ")

    print(tipo_imovel, "para", negocio, "de tamanho", tamanho , "possuindo", quartos, "quarto(s)", vagas, "vaga(s) para automóveis e" , banheiros, "banheiro(s) por R$: ", preco_maximo, )
    print("localizado na cidade de", cidade, "no bairro", bairro )

    # perguntar se o usuario gostou
    avaliacao = input("\nusuario possui interesse?:").lower()

    if avaliacao == "sim":
      print("entrar em contato com a imobiliaria! ")
    else:
      print("procurar por outro imovel" )

else:
  print("alterar filtros ou pesquisar por outro bairro!")

# PARTE 3 - CLIENTE ENTRA EM CONTATO COM IMOBILIARIA

print("FORMULÁRIO PARA CONTATO")

email_login = 0
senha = 0

nome_cliente = input("Informe o seu nome: ")

while True:
    email_cliente = input("Informe seu email (EX: seuemail@gmail.com): ")

    if "@" in email_cliente and "." in email_cliente and len(email_cliente) > 6:
        break
    else:
        print("EMAIL INVALIDO! Insira novamente Exemplo: seuemail@gmail.com")

while True:
    tel_cliente = input("Informe seu número de telefone (Ex: 11999876543): ")

    if len(tel_cliente) == 11 and tel_cliente.isdigit():
        tel_cliente = int(tel_cliente)
        break
    else:
        print("NÚMERO INVÁLIDO. O número de telefone DEVE conter 11 NUMEROS")

opcao = int(input(f"Seu número de telefone ({tel_cliente}) possui Whatsapp (1 - Sim. 0 - Não): "))

while opcao != 1 and opcao != 0:
    print("NÚMERO INVÁLIDO - INSIRA NOVAMENTE UTILIZANDO 1 - SIM ou 0 - NÃO")
    opcao = int(input(f"Seu número de telefone ({tel_cliente}) possui Whatsapp (1 - Sim. 0 - Não): "))
if opcao == 0:
    while True:
        wpp_cliente = input("Informe seu número de telefone WHATSAPP (Ex: 11999876543): ")
        if len(wpp_cliente) == 11 and wpp_cliente.isdigit():
            wpp_cliente = int(wpp_cliente)
            break
        else:
            print("NÚMERO INVÁLIDO. O número de whatsapp DEVE conter 11 NUMEROS")
else:
    print(f"Telefone ({tel_cliente}) vinculado ao WHATSAPP!)")
    wpp_cliente = tel_cliente


print("== DADOS INFORMADOS ==\n")
print(f"Nome: {nome_cliente} - Email: {email_cliente} - Telefone: {tel_cliente} - Whatsapp: {wpp_cliente}")

print("Para prosseguirmos, você terá que logar em sua conta.\nIremos realizar a verificação para notar se seu email está registrado no sistema.")

import re

if email_login == email_cliente:
    senha_login = input("Informe sua senha: ")
    while senha_login != senha:
        senha_login = input("Senha incorreta! Digite novamente: ")
else:
    print("Seu email não está registrado em nenhuma conta. Utilizando os dados do seu formulário, criaremos uma conta para você!")

    while True:
        senha = input("Crie sua senha contendo +8 caracteres e ao menos um simbolo: ")
        if len(senha) >= 8 and re.search(r"[!@#$%^&*(),.?\":{}|<>_]", senha):
            break
        else:
            print("SENHA INVÁLIDA! TENTE NOVAMENTE")

    confirmar_senha = input("Confirme sua senha: ")
    while confirmar_senha != senha:
        confirmar_senha = input("As senhas não se coindicem. Tente novamente")

print(f"Seja bem-vindo a sua conta, {nome_cliente}\n")
print("=== SOLICITAR VISITA ===")

from datetime import datetime

def agendar_visita():
  while True:
    entrada = input("Digite o dia e o horário desejado a partir de 2027 (EX: 01/01/2027 às 09:00): ")
    
    # Remove o termo ' às ' ou ' as ' para evitar quebra de formatação
    entrada_limpa = entrada.replace(" às ", " ").replace(" as ", " ").strip()

    try:
      data_visita = datetime.strptime(entrada_limpa, "%d/%m/%Y %H:%M")

      if 2027 <= data_visita.year <= 2030:
        print("=== DADOS DO CLIENTE ===\n")
        # Ajustado de %s para %S (segundos em maiúsculo) para evitar bugs de plataforma
        print(f"Nome: {nome_cliente} - Whatsapp: {wpp_cliente} - Data marcada: {data_visita.strftime('%d/%m/%Y às %H:%M:%S')}\n")
        print("Verificaremos a disponibilidade e te daremos um retorno via email.")
        return data_visita
      else: 
        print(f"ANO INVÁLIDO! O ano digitado foi {data_visita.year}. O ano deve estar entre 2027 e 2030.\n")

    except ValueError:
        print("DATA OU HORA INVÁLIDA! Verifique se o dia existe no mês e se o formato está correto (Ex: 01/01/2027 às 09:00).\n")

data_agendada = agendar_visita()

print("\n==== AVALIAÇÃO DO IMOVEL ====\n")

avaliacao = int(input("Você gostou do imóvel? (1 - Sim. 0 - Não): "))
while avaliacao != 1 and avaliacao != 0:
  print("NÚMERO INVÁLIDO - INSIRA NOVAMENTE UTILIZANDO 1 - SIM ou 0 - NÃO")
  avaliacao = int(input("Você gostou do imóvel? (1 - Sim. 0 - Não): "))

if avaliacao == 1:
  print("Que bom que gostou do imóvel!\n A seguir iremos mostrar as condições, documentos necessários, o contrato e a entrega  de chaves.")

  print("\n=== CONDIÇÕES ===")
  print("\n1- No ato da entrega das chaves, é necessário o pagamento do primeiro mês de aluguel.")

  print("\n=== DOCUMENTOS NECESSÁRIOS ===")
  print("\n1- RG\n2- Renda")

  print("\n=== CONTRATO ===")
  print("Você irá receber o CONTRATO no seu email informado.")

  print("\n=== CHAVES ===")
  print("Você irá receber o dia da entrega das CHAVES no seu email, caso não puder nesse dia, entrar em contato para remarcarmos.")
else:
  print("Agradecemos pela visita! Voltando a página de pesquisa..")
