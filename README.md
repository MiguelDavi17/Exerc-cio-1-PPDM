# Exerc-cio-1-PPDM
1° Questão 

fun main() {
    val nome: String = "Miguel"
    var idade: Int = 19
    val altura: Double = 1.75
    val cidade: String = "Sapé"
    val estudandoKotlin: Boolean = true

    println("Nome: $nome")
    println("Idade: $idade")
    println("Altura: $altura")
    println("Cidade: $cidade")
    println("Estudando Kotlin: $estudandoKotlin")
}
-------
2° Questão 
fun main() {
    val curso = "Kotlin"
    var idade = 20

    println("Curso: $curso, Idade: $idade")

    idade = 21
    println("Nova idade: $idade")

    // curso = "Java" // Erro de compilação: Val cannot be reassigned
}
----- (as variáveis que usam o: "Var" podem ser alteradas, enquanto as que usam o: "Val" não podem ser alteradas, somente lidar

3° Questão 
fun main() {
    val numero1: Int = 10
    val numero2: Int = 3

    println("Soma: ${numero1 + numero2}")
    println("Subtração: ${numero1 - numero2}")
    println("Multiplicação: ${numero1 * numero2}")
    println("Divisão: ${numero1 / numero2}")
    println("Resto da divisão: ${numero1 % numero2}")
}
------
4° Questão 
fun main() {
    var numero = 10
    println("Valor inicial: $numero")

    numero += 5
    println("Após += 5: $numero")

    numero -= 3
    println("Após -= 3: $numero")

    numero *= 2
    println("Após *= 2: $numero")

    numero /= 4
    println("Após /= 4: $numero")
}
------
5° Questão 
fun main() {
    val a: Int = 10
    val b: Int = 5

    println("a > b: ${a > b}")
    println("a < b: ${a < b}")
    println("a >= b: ${a >= b}")
    println("a <= b: ${a <= b}")
    println("a == b: ${a == b}")
    println("a != b: ${a != b}")

    val condicaoE = (a > b) && (b > 0)
    val condicaoOu = (a < b) || (b > 0)
    val condicaoNao = !(a == b)

    println("Condição && (E): $condicaoE")
    println("Condição || (OU): $condicaoOu")
    println("Condição ! (NÃO): $condicaoNao")
}
Parte 2
6° Questão 
fun main() {
    val numero: Int = 10

    if (numero % 2 == 0) {
        println("$numero é par")
    } else {
        println("$numero é ímpar")
    }
}
-----
7° Questão 
fun main() {
    val idade: Int = 18

    if (idade >= 18) {
        println("Maior de idade")
    } else {
        println("Menor de idade")
    }
}
------
8° Questão 
fun main() {
    val numero: Int = 10
    val resultado = if (numero % 2 == 0) "par" else "impar"

    println("O número $numero é $resultado")
}
------ 
9°Questão 
fun main() {
    val opcao = 2

    when (opcao) {
        1 -> println("Cadastrar")
        2 -> println("Consultar")
        3 -> println("Alterar")
        4 -> println("Excluir")
        else -> println("Opção inválida")
    }
}
------
10° Questão 
fun main() {
    val nota: Int = 8

    val situacao = when (nota) {
        in 0..4 -> "Reprovado"
        in 5..6 -> "Recuperação"
        in 7..10 -> "Aprovado"
        else -> "Nota inválida"
    }

    println("Situação: $situacao")
}
------
11° Questão 
fun main() {
    for (i in 1..10) {
        println(i)
    }
}
------- 
12° Questão 
fun main() {
    for (i in 1..9 step 2) {
        println(i)
    }
}
13° Questão 
fun main() {
    for (i in 10 downTo 1) {
        println(i)
    }
}
-------
14° Questão 
fun main() {
    val listaDeNomes = listOf("Daniel", "Elena", "Fabio")

    for (nome in listaDeNomes) {
        println(nome)
    }
}
------
15° Questão 
fun main() {
    var contador = 0

    while (contador <= 4) {
        println(contador)
        contador++
    }
}
----- 
16° Questão 
fun main() {
    var numero = 0

    do {
        println(numero)
        numero++
    } while (numero <= 4)
}
------
17° Questão 
fun saudacao() {
    println("Olá! Seja bem-vindo ao Kotlin!")
}

fun main() {
    saudacao()
}
------
18° Questão 
fun somar(a: Int, b: Int): Int {
    return a + b
}

fun main() {
    val resultado = somar(5, 3)
    println("5 + 3 = $resultado")
}
--------
19° Questão 
class Pessoa(val nome: String, val idade: Int)

fun main() {
    val pessoa1 = Pessoa("Messi", 39)
    val pessoa2 = Pessoa("Ronaldo", 41)

    println("Pessoa 1: Nome = ${pessoa1.nome}, Idade = ${pessoa1.idade}")
    println("Pessoa 2: Nome = ${pessoa2.nome}, Idade = ${pessoa2.idade}")
}
-------
20° Questão 
class Pessoa(val nome: String, val idade: Int) {
    fun saudacao() {
        println("Olá, meu nome é $nome e tenho $idade anos.")
    }
}

fun main() {
    val pessoa1 = Pessoa("Messi", 39)
    val pessoa2 = Pessoa("Cristiano", 41)

    pessoa1.saudacao()
    pessoa2.saudacao()
}