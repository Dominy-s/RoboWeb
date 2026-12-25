# RoboWeb: controle de braço robótico e CLP pela web

Projeto da **Especialização Técnica em Internet das Coisas do SENAI Uberaba (2024)**, desenvolvido a partir do código-base da turma.
Permite **movimentar um braço robótico Dobot e acionar sua garra a partir de uma página web**, integrando desenvolvimento web, servidor na nuvem e automação industrial.

## Arquitetura

```
Página web ──POST──▶ Servidor Node.js ◀──GET── Cliente Python ──Modbus TCP──▶ CLP ──Modbus──▶ Dobot (script Lua)
 (web/)              (servidornuvem)          (clienteLocal/)                 (CLP/)            (robo/)
```

1. **Página web** (`web/`): botões de cima, baixo, esquerda, direita e garra enviam o comando em JSON.
2. **Servidor** ([servidornuvem](https://github.com/Dominy-s/servidornuvem)): API em Node.js/Express que guarda o último comando.
3. **Cliente local** (`clienteLocal/client.py`): script Python que lê o comando do servidor e o escreve nas bobinas do CLP com `pyModbusTCP`.
4. **CLP** (`CLP/`): projeto CODESYS que faz a interface entre a rede e o robô.
5. **Robô** (`robo/webdobot.lua`): script Lua no Dobot que lê as bobinas via Modbus e executa os movimentos.

## Tecnologias

HTML, CSS, JavaScript, Node.js (Express), Python, pyModbusTCP, Modbus TCP, CLP (CODESYS), Lua (Dobot).

## Como executar

```bash
# cliente local (na mesma rede do CLP)
pip install pyModbusTCP requests
python3 clienteLocal/client.py
```

Na página web, coloque o endereço do seu servidor na constante `apiUrl` do arquivo `web/script.js`.

## Autor

**Dominy Donizetti Silva**, estudante de Análise e Desenvolvimento de Sistemas (IFTM)
[LinkedIn](https://www.linkedin.com/in/dominy-donizetti-b456b9249/)
