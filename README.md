<p align="center">
  <img src="https://raw.githubusercontent.com/Horizon-Earth/.github/main/profile/assets/icones/horizonte.svg" width="700" alt="Horizon Earth">
</p>

# Horizon Earth

**Explore o planeta, consulte a previsão do tempo e organize seus contatos em um aplicativo desktop.**

[Baixar](#baixar-e-executar) · [Por que criamos](#por-que-criamos-o-horizon-earth) · [Como foi desenvolvido](#como-foi-desenvolvido) · [Equipe](#equipe)

## Por que criamos o Horizon Earth

Encontrar uma cidade no mapa e entender o tempo previsto para ela costuma exigir mais de uma ferramenta. Criamos o Horizon Earth para reunir a localização e a previsão em uma interface visual: você busca um lugar, vê onde ele fica no globo e consulta as condições do tempo sem sair da tela. O projeto também reúne o sistema de login e a Agenda de Contatos da equipe, para que os três módulos possam ser usados no mesmo aplicativo.

## O que você pode fazer

- **Globo 3D:** explore o mapa, busque uma cidade ou país e visualize a localização marcada no globo. Consulte o clima atual e a previsão de sete dias.
- **Agenda de Contatos:** cadastre, encontre, edite e exclua contatos.
- **Conta:** crie uma conta local e faça login. As abas **Globo 3D** e **Agenda de Contatos** ficam disponíveis na mesma janela até você sair da sessão.

## Baixar e executar

1. Instale o **Java 17 ou superior** no computador.
2. Entre na sua conta do GitHub e abra a [página de builds do projeto original](https://github.com/Horizon-Earth/HorizonSoftware/actions/workflows/ci-integrado.yml). Escolha uma execução concluída com sucesso e baixe o arquivo do **Windows** ou do **Linux** em **Artifacts**. Os arquivos do Actions expiram; se um download não estiver disponível, use uma execução mais recente ou compile o projeto.
3. Extraia o ZIP e abra o `horizon-earth-3.0.3.jar`. Se o duplo clique não funcionar, abra um terminal na pasta extraída e execute:

   ```bash
   java -jar horizon-earth-3.0.3.jar
   ```

Não há pacote macOS publicado nessa página. Use o arquivo do seu sistema: o JavaFX inclui componentes específicos por plataforma.

**Primeiro acesso:** crie a sua conta no aplicativo. O banco é criado automaticamente na pasta do usuário (`~/.horizon-earth/data` no Linux ou `%USERPROFILE%\.horizon-earth\data` no Windows). O login local e a Agenda funcionam offline. A busca de lugares e a consulta de clima precisam de internet. Entrar com Google é opcional e exige uma configuração OAuth própria.

## Como foi desenvolvido

O aplicativo foi escrito em **Java**, com **JavaFX** para a interface e o globo 3D. O sistema de login abre uma janela que reúne a Agenda e o globo em abas. A Agenda usa classes de modelo e de acesso a dados, enquanto o globo consulta o **Open-Meteo** para localizar a cidade escolhida e buscar a previsão. Na versão integrada, o **H2** mantém as contas e os contatos no próprio computador, sem instalar MySQL ou Docker.

Para compilar a partir do código neste repositório, use um **JDK 17+** e o **Maven**:

```bash
mvn --batch-mode clean verify
java -jar target/horizon-earth-3.0.3.jar --smoke-test
```

O JAR em `target/` é gerado para o sistema em que a compilação foi executada. A [organização Horizon Earth](https://github.com/Horizon-Earth) mantém os repositórios originais. O histórico de commits e a [licença MIT](LICENSE) foram preservados nesta cópia.

## Equipe

| Autor | GitHub | Papel |
| :--- | :--- | :--- |
| **Bryan William da Costa Lima** | [Bryan9895](https://github.com/Bryan9895) | **Líder do projeto · Backend** |
| Caio Salgado Marques | [CaioStack](https://github.com/CaioStack) | Full Stack |
| Miguel Freitas | [MiguelStack](https://github.com/MiguelStack) | Full Stack |
| Murilo Belizario | [MuriStack](https://github.com/MuriStack) | Database |
| Mario Gabriel | [gabriel-msv](https://github.com/gabriel-msv) | Designer |

## Contexto acadêmico

O Horizon Earth foi desenvolvido como **trabalho final da disciplina de Programação Orientada a Objetos (POO)** do curso Técnico em Informática do **Instituto Federal do Ceará (IFCE), campus Maranguape**.
