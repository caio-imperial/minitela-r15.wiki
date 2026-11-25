# Minitela GC9002 — wiki

A documentação canônica é gerada do `docs/` do repositório e vive no site:

**→ https://caio-imperial.github.io/minitela-r15/**

Por lá:

| seção | o que tem |
|---|---|
| **Começar** | instalação, enviar imagem, **GIF animado**, tags, painel, recuperação (incluindo por UART) |
| **Referência** | protocolo AHMI, mapa da flash, formato `.acf`, codec STC, GIF (fatias e trailer), tags e IDs |
| **Ferramentas** | um verbete por script, com limites |
| **Engenharia reversa** | os três cadernos: `.acf`, firmware/flash e o `.acf` pelo código |
| **Hardware** | GC9002, o módulo, como o firmware se organiza |
| **Comunidade** | SideCar, docs GraphiChina, ideias de projeto |
| **Contribuir** | regra de evidência, checklist de PR, como testar sem brickar |
| **Legal** | escopo, licenças (código MIT, textos CC BY-SA 4.0) e o que não é redistribuído |

## Atalhos

- Repositório: <https://github.com/caio-imperial/minitela-r15>
- Trocar imagem/GIF sem wine: `./minitela_patch.py --template <acf> --out novo.acf foto.jpg --send`
- Validar um `.acf` antes de gravar: `./acf_inspect.py --diagnostico arquivo.acf`
- Issues: <https://github.com/caio-imperial/minitela-r15/issues>

Esta wiki existe só como atalho. Para corrigir ou acrescentar algo, abra um PR no
repositório — a documentação é versionada com o código.
