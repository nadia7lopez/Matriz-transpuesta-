# Matriz-transpuesta-
#Matriz transpuesta

def transponer(matriz):
    "Devuelve la transpuesta de una matriz."
    filas = len(matriz)
    columnas = len(matriz[0])
    resultado = [[0] * filas for _ in range(columnas)]
    for i in range(filas):
        for j in range(columnas):
            resultado[j][i] = matriz[i][j]
    return resultado

print("Ingresa los 9 valores de la matriz (3x3):")
A = []
for i in range(3):
    fila = []
    for j in range(3):
        valor = int(input(f"Elemento [{i}][{j}]: "))
        fila.append(valor)
    A.append(fila)

print("\nMatriz original:")
print(A)

print("\nMatriz transpuesta:")
print(transponer(A))

transponer(A)

