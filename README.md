# Jogo de Carros Animado — Flutter

Aplicativo Flutter com tema de corrida criado para praticar **animações** (implícitas, explícitas e Hero), **desenho customizado com `CustomPainter`** e **Material Design 3**. O jogador escolhe um carro na garagem e, na tela de corrida, liga o motor: o carro treme e a pista desliza em perspectiva.

Projeto acadêmico: atividade da disciplina de **Desenvolvimento Mobile** do curso de Análise e Desenvolvimento de Sistemas.

O projeto Flutter fica na pasta [`jogo_animado/`](jogo_animado).

## Telas

| Tela | O que faz |
| --- | --- |
| **Garagem** | Lista quatro carros (Turbo Vermelho, Bólido Azul, Relâmpago Amarelo e Tanque Verde). Ao tocar num card, ele se contrai e ganha borda e brilho na cor do carro; ao soltar, abre a tela de corrida |
| **Corrida** | Mostra o carro escolhido sobre uma pista desenhada em perspectiva, um painel "Desempenho do Veículo" com as barras de Velocidade Máxima e Aceleração Média, e o botão **Iniciar corrida / Parar corrida** |

## Animações e recursos visuais

| Recurso | Onde | Como foi feito |
| --- | --- | --- |
| **Animação implícita** | Cards da garagem | `AnimatedContainer` (150 ms, `Curves.easeInOut`) que muda padding, borda e sombra conforme o toque, controlado por `GestureDetector` (`onTapDown`, `onTapUp`, `onTapCancel`) |
| **Hero** | Garagem → Corrida | O ícone de cada carro usa um `Hero` com tag própria (`car_image_<id>`), e a transição entre as telas o leva de um lugar para o outro |
| **Animação explícita** | Motor do carro | `AnimationController` de 100 ms com `CurvedAnimation` e `Tween` de -1 a 1, repetido em vai e vem; um `AnimatedBuilder` aplica `Transform.translate` (até 3 px na horizontal e 1,5 px na vertical), gerando o tremor do motor |
| **Pista animada** | Fundo da corrida | Segundo `AnimationController` (300 ms, em repetição) que alimenta o `TrackPainter` |
| **CustomPainter** | Pista | `TrackPainter` desenha no `Canvas` a pista em perspectiva e a faixa central tracejada, que desce continuamente enquanto a corrida está ativa |
| **Botão reativo** | Corrida | `AnimatedBuilder` troca o ícone (play/stop) e o texto do `FilledButton` conforme o estado do controller |

Os dois `AnimationController` usam `TickerProviderStateMixin` e são liberados no `dispose()`.

## Conceitos de Flutter praticados

- Animações implícitas, explícitas e Hero
- `CustomPainter` com `shouldRepaint` e recorte de área (`clipRect`)
- Material 3: `useMaterial3`, `ColorScheme.fromSeed` em tema escuro, `FilledButton` e `surfaceContainerHighest`
- Widget reutilizável `CarStatBar` (nome, valor e cor), usado duas vezes na tela de corrida
- Navegação com `Navigator.push` passando o carro selecionado
- Organização em pastas por responsabilidade

## Estrutura

```
jogo_animado/lib/
├── main.dart                  # App, tema Material 3 escuro
├── models/
│   └── car.dart               # Modelo Car e lista dos 4 carros
├── painters/
│   └── track_painter.dart     # Desenho da pista (CustomPainter)
├── screens/
│   ├── garage_screen.dart     # Garagem (animação implícita + Hero)
│   └── racing_screen.dart     # Corrida (animação explícita + pista)
└── widgets/
    └── car_stat_bar.dart      # Barra de atributo reutilizável
```

## Como rodar

Pré-requisito: [Flutter](https://docs.flutter.dev/get-started/install) instalado e um emulador, aparelho ou desktop configurado.

```bash
git clone https://github.com/JhonathannHenrique/JogoAnimado-Flutter.git
cd JogoAnimado-Flutter/jogo_animado
flutter pub get
flutter run
```

Para a análise estática do código:

```bash
flutter analyze
```

O app usa apenas o SDK do Flutter (sem pacotes externos além do `cupertino_icons`).

---

**Autor:** Jhonathan Henrique · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
