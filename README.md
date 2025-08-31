# controle.evento.py
Portifóilio sobre cadastros de evento Fecaf
def menu():
    """Exibe o menu de opcoes para o usuario."""
    print("\n--- Sistema de Eventos UniFECAF ---")
    print("1. Cadastrar Evento")
    print("2. Atualizar Evento")
    print("3. Visualizar Eventos")
    print("4. Inscrever-se em Evento")
    print("5. Visualizar Inscricoes")
    print("6. Excluir Evento")
    print("0. Sair")

# Variáveis globais
eventos = []        # Lista de eventos
inscricoes = {}     # Dicionário para guardar inscritos por evento

def cadastrar_evento():
    """Permite ao organizador cadastrar um novo evento."""
    global eventos
    global inscricoes
    
    nome = input("Nome do evento: ").strip().capitalize()
    for evento in eventos:
        if evento["nome"] == nome:
            print("Erro: Já existe um evento com este nome.")
            return

    try:
        data = input("Data do evento (AAAA-MM-DD): ")
        descricao = input("Descrição: ")
        max_participantes = int(input("Número máximo de participantes: "))

        novo_evento = {
            "nome": nome,
            "data": data,
            "descricao": descricao,
            "max_participantes": max_participantes,
            "inscritos": 0
        }
        eventos.append(novo_evento)
        inscricoes[nome] = []
        print(f"Evento '{nome}' cadastrado com sucesso!")
    except ValueError:
        print("Entrada inválida. O número de participantes deve ser um número inteiro.")

def atualizar_evento():
    """Atualiza a data e/ou o número de vagas de um evento existente."""
    global eventos
    
    nome = input("Nome do evento a ser atualizado: ").strip().capitalize()
    
    evento_encontrado = None
    for evento in eventos:
        if evento["nome"] == nome:
            evento_encontrado = evento
            break
            
    if evento_encontrado:
        nova_data = input(f"Nova data (atual: {evento_encontrado['data']}) - deixe vazio para manter: ")
        novas_vagas = input(f"Novo número de vagas (atual: {evento_encontrado['max_participantes']}) - deixe vazio para manter: ")
        
        if nova_data:
            evento_encontrado["data"] = nova_data
        
        if novas_vagas:
            try:
                evento_encontrado["max_participantes"] = int(novas_vagas)
            except ValueError:
                print("Entrada inválida para o número de vagas. Nenhuma alteração foi feita.")
        
        print("Evento atualizado com sucesso!")
    else:
        print("Evento não encontrado.")

def visualizar_eventos():
    """Exibe todos os eventos disponíveis com seus detalhes."""
    print("\n--- EVENTOS DISPONÍVEIS ---")
    if not eventos:
        print("Nenhum evento cadastrado no momento.")
    else:
        for evento in eventos:
            vagas_restantes = evento["max_participantes"] - evento["inscritos"]
            print("-" * 30)
            print(f"Nome: {evento['nome']}")
            print(f"Data: {evento['data']}")
            print(f"Descrição: {evento['descricao']}")
            print(f"Vagas Restantes: {vagas_restantes} de {evento['max_participantes']}")
        print("-" * 30)

def inscrever_em_evento():
    """Permite a um aluno se inscrever em um evento."""
    global eventos
    global inscricoes

    nome = input("Nome do evento para inscrição: ").strip().capitalize()
    aluno = input("Nome do aluno: ").strip()

    evento_encontrado = None
    for evento in eventos:
        if evento["nome"] == nome:
            evento_encontrado = evento
            break

    if evento_encontrado:
        if evento_encontrado["inscritos"] < evento_encontrado["max_participantes"]:
            if aluno in inscricoes[nome]:
                print(f"O aluno '{aluno}' já está inscrito neste evento.")
                return

            inscricoes[nome].append(aluno)
            evento_encontrado["inscritos"] += 1
            print(f"Inscrição de '{aluno}' no evento '{nome}' realizada com sucesso!")
        else:
            print("Erro: Evento lotado!")
    else:
        print("Erro: Evento não encontrado.")

def visualizar_inscricoes():
    """Exibe a lista de inscritos para um evento específico."""
    nome = input("Nome do evento para visualizar os inscritos: ").strip().capitalize()

    if nome in inscricoes:
        if inscricoes[nome]:
            print(f"\n--- Inscritos no evento '{nome}' ---")
            for aluno in inscricoes[nome]:
                print(f"- {aluno}")
        else:
            print("Nenhum aluno inscrito neste evento ainda.")
    else:
        print("Erro: Evento não encontrado.")

def excluir_evento():
    """Remove um evento e todas as suas inscrições."""
    global eventos
    global inscricoes

    nome = input("Nome do evento a ser excluído: ").strip().capitalize()

    evento_encontrado = False
    for evento in eventos:
        if evento["nome"] == nome:
            eventos.remove(evento)
            evento_encontrado = True
            break
    
    if evento_encontrado:
        if nome in inscricoes:
            del inscricoes[nome]
        print(f"Evento '{nome}' e suas inscrições foram excluídos com sucesso.")
    else:
        print("Erro: Evento não encontrado.")


# 🚨 Só no final do arquivo coloque o loop principal
while True:
    menu()
    opcao = input("Escolha uma opção: ")
    
    if opcao == "1":
        cadastrar_evento()
    elif opcao == "2":
        atualizar_evento()
    elif opcao == "3":
        visualizar_eventos()
    elif opcao == "4":
        inscrever_em_evento()
    elif opcao == "5":
        visualizar_inscricoes()
    elif opcao == "6":
        excluir_evento()
    elif opcao == "0":
        print("Encerrando o sistema...")
        break
    else:
        print("Opção inválida. Tente novamente.")
