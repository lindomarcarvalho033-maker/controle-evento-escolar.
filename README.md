# controle-evento-escolar.

alunos = int(input("Digite a quantidade de alunos: "))
monitores = int(input("Digite a quantidade de monitores: "))
convidados = int(input("Digite a quantidade de convidados: "))

total = alunos + monitores + convidados

if convidados > 20:
    print("Não é possível realizar o evento: limite de convidados ultrapassado.")

elif total > 100:
    print("Não é possível realizar o evento: limite de ingressos ultrapassado.")

else:
    print("Evento autorizado! Todos podem participar.")
    print("Total de pessoas:", total)
