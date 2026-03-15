# Projeto-Playgrounds-

 Vamos desenvolver dois projetos simples utilizando o Xcode, focando na Programação Orientada a Objetos e explorando os conceitos que você mencionou.

# Projeto 1: Gerenciador de Tarefas

# 1. Criar a Classe de Tarefa

```swift
import Foundation

class Tarefa {
    var descricao: String
    var concluida: Bool
    
    init(descricao: String) {
        self.descricao = descricao
        self.concluida = false
    }
    
    func concluir() {
        self.concluida = true
    }
}
```

# 2. Criar a Classe Gerenciador de Tarefas

```swift
import Foundation

class GerenciadorDeTarefas {
    var tarefas: [Tarefa] = []
    
    func adicionarTarefa(descricao: String) {
        let tarefa = Tarefa(descricao: descricao)
        tarefas.append(tarefa)
    }
    
    func listarTarefas() {
        for tarefa in tarefas {
            let status = tarefa.concluida ? "Concluída" : "Pendente"
            print("Tarefa: \(tarefa.descricao) - Status: \(status)")
        }
    }
    
    func concluirTarefa(indice: Int) {
        if indice >= 0 && indice < tarefas.count {
            tarefas[indice].concluir()
        }
    }
}
```

# 3. Usando o Gerenciador de Tarefas

```swift
let gerenciador = GerenciadorDeTarefas()
gerenciador.adicionarTarefa(descricao: "Estudar Swift")
gerenciador.adicionarTarefa(descricao: "Desenvolver aplicativo")

gerenciador.listarTarefas()
gerenciador.concluirTarefa(indice: 0)
gerenciador.listarTarefas()
```

# Projeto 2: Sistema de Votação

# 1. Criar um Enum para as Opções de Voto

```swift
import Foundation

enum OpcaoVoto {
    case sim
    case nao
}
```

# 2. Criar uma Struct para Candidato

```swift
import Foundation

struct Candidato {
    var nome: String
    var votos: Int
    
    mutating func receberVoto() {
        votos += 1
    }
}
```

# 3. Criar a Classe de Votação

```swift
import Foundation

class SistemaDeVotacao {
    var candidatos: [Candidato] = []
    
    func adicionarCandidato(nome: String) {
        let candidato = Candidato(nome: nome, votos: 0)
        candidatos.append(candidato)
    }
    
    func votar(candidatoIndex: Int) {
        if candidatoIndex >= 0 && candidatoIndex < candidatos.count {
            candidatos[candidatoIndex].receberVoto()
        }
    }
    
    func resultado() {
        for candidato in candidatos {
            print("\(candidato.nome) - Votos: \(candidato.votos)")
        }
    }
}
```

# 4. Usando o Sistema de Votação

```swift
let sistema = SistemaDeVotacao()
sistema.adicionarCandidato(nome: "Candidato A")
sistema.adicionarCandidato(nome: "Candidato B")

sistema.votar(candidatoIndex: 0)
sistema.votar(candidatoIndex: 0)
sistema.votar(candidatoIndex: 1)

sistema.resultado()
```

# Conceitos Explorado:

- Controle de Fluxo: Uso de condicionais e loops.
- Coleções: Arrays para armazenar tarefas e candidatos.
- Funções: Métodos em classes para operações.
- Closures: Embora não utilizados diretamente, você pode implementar posteriormente para callbacks ou operações assíncronas.
- Enums: Usado para opções de votação.
- Structs: Usadas para definir a estrutura de um candidato.
- Concorrência: Para este exemplo simples, não foi implementada, mas pode ser explorada com `DispatchQueue` ou `async/await` em projetos mais avançados.

Esses códigos oferecem uma base sólida para começar. Você pode expandir as funcionalidades conforme desejado!
