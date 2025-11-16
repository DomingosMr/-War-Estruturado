# -War-Estruturado


/*
  Trabalho – War 

  Este código implementa:
  - struct Territorio
  - vetor de missões (strings)
  - atribuirMissao (com strcpy)
  - missões alocadas com malloc
  - verificarMissao (lógica simples)
  - atacar (rand de 1 a 6)
  - exibirMapa
  - liberarMemoria
  - main com loop básico de turnos

  Está tudo em C padrão, usando:
  stdio.h, stdlib.h, string.h, time.h
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_NOME 30
#define MAX_COR  10
#define MAX_MISSAO 100

typedef struct {
    char nome[MAX_NOME];
    char cor[MAX_COR];
    int tropas;
} Territorio;

/* ---- PROTÓTIPOS ---- */
void atribuirMissao(char* destino, char* missoes[], int totalMissoes);
int verificarMissao(char* missao, Territorio* mapa, int tamanho);
void exibirMissao(char* missao);
void atacar(Territorio* atacante, Territorio* defensor);
void exibirMapa(Territorio* mapa, int tamanho);
void liberarMemoria(Territorio* mapa, char** missoesJogadores, int numJogadores);

/* 
   Função que sorteia uma missão do vetor de missões
   e copia o texto para o destino usando strcpy.
*/
void atribuirMissao(char* destino, char* missoes[], int totalMissoes) {
    int indice = rand() % totalMissoes;   // sorteia uma posição do vetor
    strcpy(destino, missoes[indice]);     // copia a missão para o jogador
}

/*
   Função de verificação de missão.

   Aqui fizemos uma lógica simples: analisamos o texto da missão
   e aplicamos uma regra de vitória de forma bem direta.

   Exemplos de missões que vamos tratar:
   - "Conquistar 3 territorios seguidos"
   - "Conquistar 4 territorios"
   - "Controlar metade do mapa"
   - "Eliminar cor Vermelha"
   - "Eliminar cor Azul"

   OBS: Para simplificar, vamos assumir que:
   - Jogador 1 é cor "Azul"
   - Jogador 2 é cor "Vermelha"
*/
int verificarMissao(char* missao, Territorio* mapa, int tamanho) {
    // Jogador atual não é passado aqui, então esta função é genérica.
    // Quem chamar pode usar a string da missão para o jogador correspondente.

    // Missão 1: "Conquistar 3 territorios seguidos (Azul)"
    if (strncmp(missao, "Conquistar 3 territorios seguidos", 33) == 0) {
        // Verifica se existe uma sequência de 3 territórios "Azul"
        int consecutivos = 0;
        for (int i = 0; i < tamanho; i++) {
            if (strcmp(mapa[i].cor, "Azul") == 0) {
                consecutivos++;
                if (consecutivos >= 3) {
                    return 1;
                }
            } else {
                consecutivos = 0;
            }
        }
        return 0;
    }

    // Missão 2: "Conquistar 4 territorios (Azul)"
    if (strncmp(missao, "Conquistar 4 territorios", 24) == 0) {
        int count = 0;
        for (int i = 0; i < tamanho; i++) {
            if (strcmp(mapa[i].cor, "Azul") == 0) {
                count++;
            }
        }
        return (count >= 4);
    }

    // Missão 3: "Controlar metade do mapa (Vermelha)"
    if (strncmp(missao, "Controlar metade do mapa", 24) == 0) {
        int countV = 0;
        for (int i = 0; i < tamanho; i++) {
            if (strcmp(mapa[i].cor, "Vermelha") == 0) {
                countV++;
            }
        }
        // metade arredondando pra cima
        int metade = (tamanho + 1) / 2;
        return (countV >= metade);
    }

    // Missão 4: "Eliminar cor Vermelha"
    if (strncmp(missao, "Eliminar cor Vermelha", 21) == 0) {
        for (int i = 0; i < tamanho; i++) {
            if (strcmp(mapa[i].cor, "Vermelha") == 0 && mapa[i].tropas > 0) {
                return 0; // ainda existe território vermelho com tropa
            }
        }
        return 1;
    }

    // Missão 5: "Eliminar cor Azul"
    if (strncmp(missao, "Eliminar cor Azul", 17) == 0) {
        for (int i = 0; i < tamanho; i++) {
            if (strcmp(mapa[i].cor, "Azul") == 0 && mapa[i].tropas > 0) {
                return 0; // ainda existe território azul com tropa
            }
        }
        return 1;
    }

    // Se a missão não bate com nenhuma das acima, consideramos não cumprida
    return 0;
}

/*
   Exibe a missão (apenas uma vez no início do jogo, conforme requisito).
*/
void exibirMissao(char* missao) {
    printf("SUA MISSAO: %s\n", missao);
}

/*
   Função de ataque:
   - Usa rand() para rolar dados de 1 a 6 para atacante e defensor
   - Se atacante vence: defensor muda de cor e recebe metade das tropas do atacante
   - Se atacante perde: atacante perde 1 tropa
*/
void atacar(Territorio* atacante, Territorio* defensor) {
    if (atacante == NULL || defensor == NULL) return;

    int dadoAtacante = (rand() % 6) + 1;
    int dadoDefensor = (rand() % 6) + 1;

    printf("Dado atacante: %d | Dado defensor: %d\n", dadoAtacante, dadoDefensor);

    if (dadoAtacante > dadoDefensor) {
        // atacante vence
        int tropasTransferidas = atacante->tropas / 2;
        if (tropasTransferidas <= 0) tropasTransferidas = 1;

        printf("Atacante venceu! Conquistou o territorio %s.\n", defensor->nome);

        // muda cor do defensor para a cor do atacante
        strcpy(defensor->cor, atacante->cor);
        defensor->tropas = tropasTransferidas;

        atacante->tropas -= tropasTransferidas;
        if (atacante->tropas < 0) atacante->tropas = 0;
    } else {
        // defensor vence
        printf("Defensor resistiu! Atacante perde 1 tropa.\n");
        if (atacante->tropas > 0) {
            atacante->tropas -= 1;
        }
    }
}

/*
   Exibe o mapa com os territórios, cores e tropas.
*/
void exibirMapa(Territorio* mapa, int tamanho) {
    printf("\n----- MAPA -----\n");
    for (int i = 0; i < tamanho; i++) {
        printf("[%d] %s - Cor: %s - Tropas: %d\n",
               i, mapa[i].nome, mapa[i].cor, mapa[i].tropas);
    }
    printf("----------------\n");
}

/*
   Libera toda memória alocada dinamicamente:
   - vetor de Territorio
   - vetor de missões dos jogadores
*/
void liberarMemoria(Territorio* mapa, char** missoesJogadores, int numJogadores) {
    if (mapa != NULL) {
        free(mapa);
    }

    if (missoesJogadores != NULL) {
        for (int i = 0; i < numJogadores; i++) {
            if (missoesJogadores[i] != NULL) {
                free(missoesJogadores[i]);
            }
        }
        free(missoesJogadores);
    }
}

/*
   Função principal:
   - cria um mapa com alguns territórios
   - define dois jogadores: Azul e Vermelha
   - sorteia uma missão para cada
   - mostra as missões apenas no início
   - simula turnos com ataques
   - ao final de cada turno, verifica se alguém cumpriu a missão
*/
int main() {
    srand((unsigned int)time(NULL)); // semente para números aleatórios

    // Definição das missões (vetor de strings)
    char* missoes[] = {
        "Conquistar 3 territorios seguidos (Azul)",
        "Conquistar 4 territorios (Azul)",
        "Controlar metade do mapa (Vermelha)",
        "Eliminar cor Vermelha",
        "Eliminar cor Azul"
    };
    int totalMissoes = sizeof(missoes) / sizeof(missoes[0]);

    int numJogadores = 2;
    char* coresJogadores[] = {"Azul", "Vermelha"};

    // Alocação dinâmica das missões de cada jogador
    char** missoesJogadores = (char**) malloc(numJogadores * sizeof(char*));
    if (missoesJogadores == NULL) {
        printf("Erro ao alocar memoria para missoes dos jogadores.\n");
        return 1;
    }

    for (int i = 0; i < numJogadores; i++) {
        missoesJogadores[i] = (char*) malloc(MAX_MISSAO * sizeof(char));
        if (missoesJogadores[i] == NULL) {
            printf("Erro ao alocar memoria para missao do jogador %d.\n", i+1);
            return 1;
        }
        // zera string
        memset(missoesJogadores[i], 0, MAX_MISSAO);
        // sorteia missão
        atribuirMissao(missoesJogadores[i], missoes, totalMissoes);
    }

    // Cria o mapa de territórios dinamicamente
    int tamanhoMapa = 6;
    Territorio* mapa = (Territorio*) calloc(tamanhoMapa, sizeof(Territorio));
    if (mapa == NULL) {
        printf("Erro ao alocar memoria para o mapa.\n");
        liberarMemoria(NULL, missoesJogadores, numJogadores);
        return 1;
    }

    // Inicializa territórios (exemplo simples)
    for (int i = 0; i < tamanhoMapa; i++) {
        sprintf(mapa[i].nome, "Territorio_%d", i+1);
        // alterna as cores no início
        if (i % 2 == 0) {
            strcpy(mapa[i].cor, "Azul");
        } else {
            strcpy(mapa[i].cor, "Vermelha");
        }
        mapa[i].tropas = (rand() % 5) + 1; // 1 a 5 tropas
    }

    // Exibe a missão de cada jogador APENAS uma vez (início)
    for (int i = 0; i < numJogadores; i++) {
        printf("\nJogador %d - Cor: %s\n", i+1, coresJogadores[i]);
        exibirMissao(missoesJogadores[i]);
    }

    int turno = 0;
    int maxTurnos = 50;   // limite só para evitar loop infinito
    int vencedor = -1;

    // Loop de turnos
    while (turno < maxTurnos && vencedor == -1) {
        int jogadorAtual = turno % numJogadores;
        char* corAtual = coresJogadores[jogadorAtual];

        printf("\n=== TURNO %d - Jogador %d (%s) ===\n",
               turno+1, jogadorAtual+1, corAtual);

        exibirMapa(mapa, tamanhoMapa);

        // Verifica missão do jogador atual (silenciosamente)
        if (verificarMissao(missoesJogadores[jogadorAtual], mapa, tamanhoMapa)) {
            vencedor = jogadorAtual;
            break;
        }

        int idxAtacante, idxDefensor;

        printf("Digite indice do territorio ATACANTE (ou -1 para pular turno): ");
        if (scanf("%d", &idxAtacante) != 1) {
            // leitura inválida -> limpa buffer
            while (getchar() != '\n');
            printf("Entrada invalida. Pulando turno.\n");
            turno++;
            continue;
        }

        if (idxAtacante == -1) {
            printf("Jogador optou por nao atacar neste turno.\n");
            turno++;
            continue;
        }

        if (idxAtacante < 0 || idxAtacante >= tamanhoMapa) {
            printf("Indice de atacante invalido.\n");
            turno++;
            continue;
        }

        // Verifica se o território atacante é do jogador atual
        if (strcmp(mapa[idxAtacante].cor, corAtual) != 0) {
            printf("Voce so pode atacar usando territorios da sua cor (%s).\n", corAtual);
            turno++;
            continue;
        }

        printf("Digite indice do territorio DEFENSOR: ");
        if (scanf("%d", &idxDefensor) != 1) {
            while (getchar() != '\n');
            printf("Entrada invalida. Pulando turno.\n");
            turno++;
            continue;
        }

        if (idxDefensor < 0 || idxDefensor >= tamanhoMapa) {
            printf("Indice de defensor invalido.\n");
            turno++;
            continue;
        }

        // O defensor deve ser inimigo
        if (strcmp(mapa[idxDefensor].cor, corAtual) == 0) {
            printf("Voce deve atacar um territorio inimigo, nao da mesma cor.\n");
            turno++;
            continue;
        }

        // Executa o ataque
        atacar(&mapa[idxAtacante], &mapa[idxDefensor]);

        // Depois do ataque, verifica se algum jogador cumpriu a missão
        for (int j = 0; j < numJogadores; j++) {
            if (verificarMissao(missoesJogadores[j], mapa, tamanhoMapa)) {
                vencedor = j;
                break;
            }
        }

        turno++;
    }

    if (vencedor != -1) {
        printf("\n>>> FIM DE JOGO! <<<\n");
        printf("Jogador %d (%s) cumpriu a missão!\n", vencedor+1, coresJogadores[vencedor]);
        printf("Missao: %s\n", missoesJogadores[vencedor]);
        exibirMapa(mapa, tamanhoMapa);
    } else {
        printf("\nNinguem cumpriu a missao dentro do limite de turnos.\n");
    }

    liberarMemoria(mapa, missoesJogadores, numJogadores);

    return 0;
}
