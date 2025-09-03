# Perceptron
Este repositório contém um exemplo simples de um perceptron implementado em **Python**.
## Descrição
O código neste repositório demonstra uma implementação básica de um perceptron, incluindo funções
para calcular a entrada e a saída do perceptron. O perceptron é um tipo de rede neural artificial usada
para classificação binária.
## Código
```python
def main():
    print("Hello, World!")
    print("This is the main file.")
    print(
        "The result of the perceptron input is: ",
        perceptron_input([1, 2, 3], [0.1, 0.2, 0.3], 0.4),
    )
    print(
        "The result of the perceptron output is: ",
        perceptron_output([1, 2, 3], [0.1, 0.2, 0.3], 0.4),
    )


def perceptron_input(inputs, weights, bias):
    """
    CalculateCalculate the perceptron input.

    :param inputs: List of input values
    :param weights: List of weights corresponding to the inputs
    :param bias: Bias value
    :return: The result of the weighted sum of inputs plus the bias
    """
    weighted_sum = sum(i * w for i, w in zip(inputs, weights))
    return weighted_sum + bias


def perceptron_output(inputs, weights, bias):
    """
    Calculate the perceptron output.

    :param inputs: List of input values
    :param weights: List of weights corresponding to the inputs
    :param bias: Bias value
    :return: The output of the perceptron
    """
    return 1 if perceptron_input(inputs, weights, bias) >= 0 else 0


if __name__ == "__main__":
    main()
```
## Conceito 
Perceptron é uma rede neural de camada única. O Perceptron é um marco porque abriu caminho para o desenvolvimento de redes neurais e da Inteligência Artificial moderna.

## Funcionamento
O Perceptron é considerado um classificador linear. Isso significa que ele só consegue separar dados de forma reta. Em duas dimensões, seria como traçar uma linha; em três dimensçoes, um plano. Isso funciona bem para problemas simples, como distinguir duas situações em que os dados se separam de forma clara. Mas ele tem uma limitação grande: se os dados não puderem ser separados como uma linha ou um plano, o perceptron não consegue resolver.

## Código
No código não existe a parte de treinamento do perceptron, ou seja, os pesos e o bias já foram definidos manualmente. 

## Aplicação na Prática
Um exemplo em que um perceptron simples poderia ser útil é na classificação de e-mails entre spam e não spam. Ele poderia receber como entrada coisas como a quantidade de links no e-mail, certas palavras suspeitas e até símbolos repetidos. Com esses dados, ele somaria tudo, aplicaria os pesos e decidiria se aquele e-mail é spam (1) ou não-spam (0).
Esse tipo de aplicação funciona porque, em alguns casos, só essas características básicas já conseguem separar bem as duas classes sem precisar de um modelo mais avançado. 
