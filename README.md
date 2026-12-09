# Modelo conceitual das relações do diploma digital brasileiro

Este repositório apresenta um diagrama das estruturas e dos encadeamentos de informação do diploma digital brasileiro, elaborado a partir da análise documental dos esquemas XSD da versão 1.05, com referência ao arquivo `leiauteDiplomaDigital_v1.05.xsd`. O material permite acompanhar os vínculos entre o documento, o diplomado, o curso, as instituições emissora e registradora e as informações de registro.

**Comece por este guia e, em seguida, consulte o diagrama em PDF.** A visão geral orienta a localização dos componentes; os rótulos, as relações e as multiplicidades devem ser examinados com ampliação.

## Resumo

Este artigo tem como objetivo apresentar e discutir os fundamentos conceituais, estruturais e arquiteturais necessários ao desenvolvimento de uma ontologia operacional baseada em dados abertos ligados, voltada à representação do domínio dos diplomas digitais emitidos por Instituições de Ensino Superior brasileiras. A obrigatoriedade do diploma digital, instituída pelas Portarias do Ministério da Educação nº 330/2018 e nº 554/2019, evidenciou desafios de interoperabilidade entre sistemas acadêmicos heterogêneos e plataformas governamentais. Embora sua emissão utilize arquivos XML padronizados, essa estrutura não explicita, por si só, os significados e as relações necessários à interoperabilidade semântica. A pesquisa, de natureza qualitativa e exploratório-descritiva, empregou análise documental e as quatro primeiras etapas da OntoForInfoScience. Os resultados compreenderam a sistematização da estrutura e das dependências dos arquivos XML e XSD, um modelo conceitual geral, um modelo conceitual detalhado e um mapeamento preliminar de possíveis correspondências com vocabulários controlados e esquemas de metadados, considerados à luz dos princípios FAIR. Os resultados indicam a viabilidade conceitual e metodológica do desenvolvimento futuro da ontologia, sem demonstrar que a interoperabilidade semântica tenha sido efetivamente alcançada.

**Palavras-chave:** diploma digital; ontologia; web semântica, interoperabilidade, princípios FAIR

## Abstract

This article aims to present and discuss the conceptual, structural, and architectural foundations required for the development of a Linked Open Data–based operational ontology designed to represent the domain of digital diplomas issued by Brazilian higher education institutions. The mandatory adoption of digital diplomas, established by Ministry of Education Ordinances No. 330/2018 and No. 554/2019, highlighted interoperability challenges between heterogeneous academic systems and government platforms. Although digital diplomas are issued using standardized XML files, this structure alone does not make explicit the meanings and relationships required for semantic interoperability. This qualitative, exploratory-descriptive study employed document analysis and the first four stages of OntoForInfoScience. The results comprised the systematization of the structure and dependencies of XML and XSD files, a general conceptual model, a detailed conceptual model, and a preliminary mapping of potential correspondences with controlled vocabularies and metadata schemas, considered in light of the FAIR principles. The results indicate the conceptual and methodological feasibility of the ontology’s future development, without demonstrating that semantic interoperability has been effectively achieved.

**Keywords:** digital diploma, ontology, semantic web, interoperability, FAIR Principles

## Acessar o diagrama

| Ação | Acesso |
| --- | --- |
| Visualizar no GitHub | [Abrir o diagrama completo em PDF](digrama_vpp_diploma.pdf) |
| Baixar o arquivo | [Baixar o PDF para leitura com ampliação](https://github.com/renanteixeirasouza/DiplomaDigital/raw/refs/heads/main/digrama_vpp_diploma.pdf) |
| Consultar a versão de referência | [PDF no commit a74db4c](https://github.com/renanteixeirasouza/DiplomaDigital/blob/a74db4c23f102a7210c439950bd0cd1caee7d884/digrama_vpp_diploma.pdf) |

**Para uma leitura detalhada, recomenda-se baixar o PDF e abri-lo em um leitor com ferramentas de zoom e deslocamento da página.** O diagrama ocupa uma página em orientação horizontal. Na opção “ajustar à página”, os textos ficam pequenos; amplie a região de interesse e acompanhe as conexões entre os blocos. Se o navegador abrir o arquivo em vez de baixá-lo, use o botão de download do visualizador.

## Percurso sugerido de leitura

1. **Localize o documento e seu núcleo informacional.** Comece por `TDiploma` e por sua ligação `infDiploma` com `TInfDiploma`, na região central do diagrama.
2. **Examine os dados do diploma.** A partir de `TInfDiploma`, acompanhe `DadosDiploma` até `TDadosDiploma_attrs`. Nesse bloco, identifique os vínculos com `TDadosDiplomado_attrs`, `TDadosCurso` e `TDadosIesEmissora`: titular, formação e instituição emissora.
3. **Examine os dados do registro.** Retorne a `TInfDiploma` e siga `DadosRegistro` até `TDadosRegistro`. Observe os componentes `IesRegistradora` e `LivroRegistro` e os tipos associados. Nos blocos de livro de registro, localize números, datas, processo e responsável.
4. **Compare as variantes.** Examine separadamente os blocos cujos nomes incluem `NSF` e `PorDecisaoJudicial`. Compare os atributos e vínculos apresentados em cada estrutura, sem pressupor que todas as variantes se apliquem simultaneamente ao mesmo diploma.
5. **Consulte os tipos de apoio.** Acompanhe, conforme a dúvida de leitura, os componentes de assinantes, identificação, endereço, atos regulatórios e valores enumerados.

Esse percurso é uma orientação para explorar o desenho, não uma sequência de execução de um sistema nem um fluxo obrigatório de emissão ou registro.

## Como interpretar a notação

| Elemento visual | Orientação de leitura |
| --- | --- |
| Bloco com um nome de tipo | Identifica uma estrutura representada no modelo. Muitos nomes começam com `T` e retomam a nomenclatura dos esquemas analisados. |
| Expressão como `DadosCurso : TDadosCurso` | Apresenta o nome do componente à esquerda e seu tipo à direita dos dois-pontos. |
| Linha com rótulo | Permite acompanhar a ligação entre os blocos. Leia o rótulo e os extremos da conexão; sua posição no desenho não define uma ordem temporal. |
| Multiplicidade `1` | Uma ocorrência na relação em que a indicação aparece. |
| Multiplicidade `0..1` | Nenhuma ou uma ocorrência. |
| Multiplicidade `0..*` | Nenhuma, uma ou várias ocorrências. |
| Marcador `<<enumeration>>` | Reúne valores enumerados, como os apresentados para modalidade, grau ou título conferido. |
| Marcadores `<<complexType>>` e `<<simpleType>>` | São rótulos presentes na representação dos tipos. Para determinar sua definição normativa, consulte o esquema XSD de origem. |
| Prefixo `@` | Sinaliza atributos XML nos pontos em que essa convenção é utilizada no desenho, como em `@id` e `@ambiente`. |

As cores auxiliam a localização visual dos blocos. Este guia não lhes atribui um significado normativo. Quando uma multiplicidade ou convenção não estiver explícita, não a deduza apenas da cor, da direção da seta ou da proximidade dos elementos.

## Escopo e limites de interpretação

O diagrama registra uma representação conceitual e estrutural do recorte documental analisado. Ele pode apoiar a identificação de componentes e o exame de suas relações, mas **não substitui os esquemas XSD e a documentação normativa correspondentes**.

Este arquivo não é uma ontologia operacional em RDF/OWL, um validador de documentos XML ou uma ferramenta de verificação de assinaturas digitais. Sua disponibilização, por si só, não demonstra interoperabilidade entre sistemas ou validade jurídica de diplomas.

A referência à versão 1.05 delimita a base documental do modelo; não significa que o desenho represente a versão normativa mais recente. A leitura deve considerar os rótulos e as particularidades do arquivo disponibilizado, sem presumir que o desenho tenha sido submetido a validação formal de todas as suas convenções.

## Arquivo disponibilizado

- [`digrama_vpp_diploma.pdf`](digrama_vpp_diploma.pdf): diagrama conceitual para consulta e download. O nome original foi preservado para manter a compatibilidade dos links existentes.

Para direcionar leitores de um artigo, prefira o endereço desta página de apresentação. Para identificar exatamente a versão consultada, registre também o link permanente do PDF, associado ao commit correspondente.

## Autores

- Renan Teixeira de Souza
- Henrique Monteiro Cristóvão
- Daniela Lucas da Silva Lemos

## Como citar

Para citar o artigo associado ao modelo conceitual, utilize a referência:

SOUZA, Renan Teixeira; CRISTOVÃO, Henrique Monteiro; LEMOS, Daniela Lucas da Silva. **Fundamentação para uma ontologia interoperável em dados abertos ligados no domínio dos diplomas digitais de instituições de ensino superior brasileiras**. *Em Questão*, Porto Alegre, v. 33, e-152277, 2027. DOI: [https://doi.org/10.1590/1808-5245.33.15227](https://doi.org/10.1590/1808-5245.33.15227).

## Licença

O diagrama conceitual e os textos de autoria própria disponibilizados neste repositório estão licenciados sob a [Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br).

É permitido compartilhar e adaptar esse material, observadas as seguintes condições:

- **Atribuição:** dar o crédito apropriado aos autores, incluir o link da licença e indicar eventuais alterações, sem sugerir endosso dos autores ao uso realizado.
- **NãoComercial:** não utilizar o material para fins comerciais.
- **CompartilhaIgual:** distribuir as adaptações sob a mesma licença.

A licença abrange as contribuições autorais deste repositório. Documentos normativos, esquemas XSD e outros materiais de terceiros mencionados permanecem sujeitos às respectivas condições de uso.

Consulte o [texto jurídico da licença](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.pt) para conhecer os termos completos.
