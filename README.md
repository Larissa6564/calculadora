# calculadora
def calculadora(num1, num2, operacao):
    # 1. Soma
    if operacao == 1:
        return num1 + num2
    # 2. Subtração
    elif operacao == 2:
        return num1 - num2
    # 3. Multiplicação
    elif operacao == 3:
        return num1 * num2
    # 4. Divisão
    elif operacao == 4:
        # Tratamento opcional para evitar divisão por zero
        if num2 != 0:
            return num1 / num2
        else:
            return "Erro: Divisão por zero"
    # Caso a operação não exista
    else:
        return 0

# --- Testando a função ---
# Você pode alterar os valores abaixo para testar no seu IDE
print("Soma (1):", calculadora(10, 5, 1))          # Esperado: 15
print("Subtração (2):", calculadora(10, 5, 2))     # Esperado: 5
print("Multiplicação (3):", calculadora(10, 5, 3)) # Esperado: 50
print("Divisão (4):", calculadora(10, 5, 4))       # Esperado: 2.0
print("Operação Inválida (5):", calculadora(10, 5, 5)) # Esperado: 0
