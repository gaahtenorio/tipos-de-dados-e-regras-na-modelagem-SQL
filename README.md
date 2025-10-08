# tipos-de-dados-e-regras-na-modelagem-SQL
Tipos de Dados e Regras de Integridade na Modelagem SQL: Guia Completo com Exemplos

Introdução
    A modelagem de dados é um processo essencial no projeto de bancos de dados e sistemas de informação, pois ela envolve a criação de representações estruturadas e organizadas dos dados que uma organização precisa armazenar, acessar e gerenciar.
    A modelagem de dados é fundamental para garantir que os dados sejam armazenados de forma eficaz, facilmente acessíveis e mantenham a integridade e a consistência.
    Dessa maneira, a modelagem de dados desempenha um papel essencial na criação de sistemas de informação eficientes e confiáveis.
Tipos de Dados em SQL:
Os tipos de dados determinam o tipo de informação que pode ser armazenada em uma tabela de banco de dados. Eles ajudam o sistema a organizar, validar e manipular os dados corretamente. 

Numéricos (INT, DECIMAL, FLOAT)
•	INT usa para números inteiros, como quantidade de itens, idade, ou códigos sem casas decimais.
•	DECIMAL especifica números com casas decimais fixas, ideal quando precisa de precisão, como valores financeiros ou medições exatas.
•	FLOAT permite números com casas decimais flutuantes, ótimo para valores científicos ou resultados aproximados, mas cuidado: pode perder precisão em algumas situações.

Tipos Numéricos Exatos
Os tipos numéricos exatos no SQL Server são essenciais para representar números com precisão total, seja em formatos inteiros ou decimais. A categoria inclui o, amplamente utilizado para armazenar valores booleanos, e se estende aos tipos e cada um destinado a inteiros de variados intervalos de tamanho. Para valores que demandam precisão decimal fixa, os tipos e são as escolhas ideais. Além disso, para a manipulação de valores monetários com exatidão, o SQL Server disponibiliza os tipos e . Esses tipos são projetados para facilitar operações financeiras, garantindo precisão nos cálculos e armazenamento eficiente. Money Smallmoney
Tipo de Dado	Valor Mínimo	Valor Máximo	Tamanho (em bytes)
bit	0	1	1/8
tinyint	0	255	1
smallint	-32,768	32,767	2
int	-2,147,483,648	2,147,483,647	4
bigint	-9,223,372,036,854,775,808	9,223,372,036,854,775,807	8
decimal(p, s)	Varia com precisão e escala	Varia com precisão e escala	5-17
numeric(p, s)	Varia com precisão e escala	Varia com precisão e escala	5-17
money	-922,337,203,685,477.5808	922,337,203,685,477.5807	8
smallmoney	-214,748.3648	214,748.3647	4

Tipos numéricos aproximados

Para representações numéricas que não requerem precisão absoluta, o SQL Server oferece tipos numéricos aproximados, como e. Esses tipos são ideais para armazenar números em formatos científicos ou quando trabalhamos com grandes intervalos de valores, onde uma aproximação é aceitável. float  real

Tipo de matriz	Valor mínimo	Valor máximo	Tamanho (em bytes)	Precisão
float	-1,79E+308	1.79E+308	4 ou 8	Depende de n
real	-3.40E+38	3.40E+38	4	7 dígitos


Texto (VARCHAR, CHAR, TEXT)
•	VARCHAR serve para textos de tamanho variável. Bom para nomes, emails, descrições, algo que pode ter três ou trezentos caracteres.
•	CHAR guarda textos de tamanho fixo, então cada entrada naquele campo vai ocupar sempre o mesmo espaço. Funciona para siglas, códigos padronizados, UF de estado.
•	TEXT entra em ação para textos grandes, como comentários extensos, históricos ou documentos.


Data e hora (DATE, DATETIME, TIMESTAMP)
•	DATE armazena apenas a data (ano, mês, dia).
•	DATETIME traz data e hora combinadas, então guarda até segundo e milésimo se precisar.
•	TIMESTAMP é pensado para registrar momento exato de uma ação, quase sempre marcado em UTC. Perfeito para rastrear quando uma linha foi criada, por exemplo.

Booleano, binário e outros específicos
•	BOOLEAN geralmente salva verdadeiro ou falso. Ideal para campos de "ativo", "aceitou termos", "enviado".
•	BINARY/VARBINARY guarda arquivos, imagens, senhas criptografadas e conteúdos não textuais.
•	Outros tipos: em bancos mais robustos, aparece ainda UUID, ENUM, e tipos geométricos, cada um para cenários muito específicos.

Esses tipos não são usados toda hora, mas quando aparecem, resolvem questões bem práticas, por exemplo, ENUM para limitar opções de status, ou UUID para identificadores únicos.

Regras e Restrições de Integridade em SQL

A integridade de dados se refere à acurácia, completude e consistência dos dados armazenados em um sistema de banco de dados relacional (ou outro sistema). Isso garante que os dados armazenados possam ser armazenados, consultados e utilizados com confiabilidade, sendo assim dados íntegros, por isso o nome integridade de dados.

Garantir a qualidade dos dados é tão importante quanto armazená-los. Regras conhecidas como restrições de integridade ajudam a manter a precisão e consistência dos dados.

Integridade da Entidade

A integridade de entidade nada mais é que a integridade da tabela, isto é conseguido através das Primary Keys ou Uniques, uma tabela sem PK ou Unique é uma tabela sem integridade de entidade, é muito comum pegarmos tabelas sem PK, alguns colocam campo identity e não se preocupam com as PK´s, mas esquecem que o campo identity não garante a não duplicidade.

Restrições de Integridade de Entidade: Essa forma de restrição afirma que nenhum valor de chave primária (PK) pode ser NULL, pois o seu valor é utilizado para identificar tuplas individuais em uma relação (tabela). Isso significa, que caso exista um valor NULL para uma chave primária, não será possível identificar uma tupla e por consequência, não poderíamos utilizar estas tuplas para referenciá-las em outras relações(tabelas), pois não conseguiríamos distingui-las.

Integridade Referencial
Regras que mantêm a relação entre tabelas, usando chaves estrangeiras (FOREIGN KEY). Estas garantem que valores em uma tabela correspondam a valores válidos em outra, evitando dados "órfãos".

Restrições de Integridade Referencial: É utilizada entre duas relações e usada para manter a consistência entre tuplas nas duas relações. Esta restrição afirma que uma tupla em uma relação que referencia outra relação, precisa se referir a uma tupla existente nessa relação(daí a importância da chave primária não ser nula). Esta restrição, de forma resumida, garante o vínculo ou relacionamento entre duas tabelas (relações) a partir do uso das chaves primárias ou chave alternativa definida com UNIQUE, onde essa chave primária, que pertence a uma tabela(relação) específica, será referenciada em outra tabela(relação) como sendo chave estrangeira(FK). Quando o atributo referente a chave estrangeira em uma tabela não está preenchido com o valor da chave primária da outra tabela, ele então será preenchido com o valor NULL, para fins de garantir a integridade.

Integridade da Chave
Além das chaves primárias, existem regras para:

Chave única (UNIQUE) — garante valores únicos, mas permite valores nulos.

Not Null — garante que a coluna não tenha valores nulos.

Check — garante que os valores em uma coluna satisfaçam uma condição específica.

Essas regras coletivamente mantêm a coerência dos dados armazenados.

Restrições de Integridade de Chave: Por exemplo, o uso de chave primária(PK), ela representa um identificador único para cada tupla da tabela, ou seja, ele não pode se repetir. Mas, além da chave primária, existem a chaves candidatas, onde surge a possibilidade de se usar outro atributo como chave, mas por algum motivo, apenas um foi definido por ser a chave a primária. Agora, imagine que você queira garantir que este outro atributo, que não é chave primária, não seja repetido em alguma tabela, por uma regra de negócio estabelecida. Neste caso você pode se valer de uma cláusula em SQL, chamada UNIQUE, para garantir que este atributo não seja repetido na mesma tabela em tuplas diferentes.

Referências: 
https://www.alura.com.br/artigos/o-que-e-sql#modelagem-de-dados
https://www.erathos.com/en/blog/tipos-de-dados-em-sql
https://www.bosontreinamentos.com.br/modelagem-de-dados/modelagem-de-dados-restricoes-de-integridade/
https://www.mco2.com.br/artigos/guia-completo-dos-tipos-de-dados-no-sql-server.html
https://blog.grancursosonline.com.br/modelo-relacional-conceitos-sobre-restricoes-de-integridade/
