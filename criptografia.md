# Laboratório de Criptografia Clássica e Moderna

## 1. Objetivo

Compreender e aplicar conceitos de criptografia clássica e moderna por meio de atividades práticas utilizando a ferramenta JCryptTool, analisando os métodos de proteção, codificação e segurança das informações.

## 2. Ambiente e ferramentas utilizadas

- Ferramenta: JCryptTool.
- Área: Defesa Cibernética.
- Atividade: Criptografia e descriptografia.
- Algoritmos estudados: Cifra de César, AES e RSA.

## 3. Cifra de César – Criptografia Clássica

A Cifra de César é um método clássico de substituição, no qual cada letra da mensagem é deslocada determinada quantidade de posições no alfabeto.

**Exemplo prático:**

- Mensagem original: CASA
- Deslocamento: 2 posições.
- Mensagem criptografada: ECUC.

**Funcionamento:**
- Criptografia: deslocamento das letras.
- Descriptografia: retorno das letras às posições originais.

**Análise de segurança:**

É um método simples e vulnerável a ataques de força bruta e análise de frequência. Não é recomendado para proteger informações sensíveis.

## 4. AES – Advanced Encryption Standard

O AES é um algoritmo de criptografia simétrica utilizado para proteger informações digitais.

**Características:**
- Utiliza a mesma chave para criptografar e descriptografar.
- Trabalha com blocos de 128 bits.
- Possui chaves de 128, 192 ou 256 bits.
- É amplamente utilizado na proteção de dados.

**Aplicações:**
- Proteção de arquivos.
- Criptografia de dados armazenados.
- Segurança de informações em sistemas computacionais.

**Análise de segurança:**

O AES é considerado seguro quando implementado corretamente, com gerenciamento adequado das chaves e utilização de modos de operação apropriados.

## 5. RSA – Rivest-Shamir-Adleman

O RSA é um algoritmo de criptografia assimétrica que utiliza um par de chaves matematicamente relacionadas.

**Características:**
- Chave pública: utilizada para criptografar dados ou verificar assinaturas.
- Chave privada: utilizada para descriptografar dados ou gerar assinaturas.
- Baseia-se na dificuldade matemática da fatoração de grandes números inteiros.

**Aplicações:**
- Troca segura de informações.
- Assinaturas digitais.
- Certificados digitais.
- Infraestrutura de Chaves Públicas (PKI).

**Análise de segurança:**

A segurança do RSA depende do tamanho da chave, da implementação e do uso de mecanismos criptográficos adequados.

## 6. Comparação dos algoritmos

| Característica | César | AES | RSA |
|---|---|---|---|
| Tipo | Clássica | Simétrica | Assimétrica |
| Chaves | Deslocamento | Uma chave secreta | Pública e privada |
| Segurança | Baixa | Alta | Alta, com parâmetros adequados |
| Aplicação | Educacional | Proteção de dados | Troca de chaves e assinaturas |

## 7. Conhecimentos desenvolvidos

- Fundamentos de criptografia.
- Criptografia simétrica e assimétrica.
- Criptografia e descriptografia de mensagens.
- Gerenciamento de chaves criptográficas.
- Segurança da informação.
- Identificação de vulnerabilidades em métodos clássicos.

## 8. Importância para a Defesa Cibernética

A criptografia é um dos pilares da segurança da informação, contribuindo para:

- Confidencialidade dos dados.
- Integridade das informações, quando combinada com mecanismos adequados.
- Autenticidade e verificação de identidade.
- Proteção das comunicações.
- Segurança de sistemas e aplicações.

## 9. Conclusão

O laboratório permitiu compreender as diferenças entre métodos de criptografia clássica, simétrica e assimétrica.

A atividade contribuiu para o desenvolvimento de conhecimentos fundamentais em segurança da informação e proteção de dados, importantes para a atuação em Defesa Cibernética.

## 10. Identificação do projeto

**Área:** Defesa Cibernética  
**Atividade:** Laboratório prático de criptografia  
**Ferramenta:** JCryptTool  
**Status:** Documentação de estudos práticos.
