No dia 07/11/2026 pude participar do [Dev Talks](https://devtalks.com.br/). Foi a minha primeira participação, e com certeza não será a última.

Pude encontrar ex-colegas de trabalho, além de conhecer pessoas novas e obter novos conhecimentos para ter um perfil profissional melhor desenvolvido.

# Começando o dia

Cheguei no evento as 07:50, com o evento previsto para iniciar as 08:00 e acabar as 18:00, porém como se não bastasse o tornado que afetou a cidade de Chapecó dia 04/11/2026, ainda houve uma leva de chuva que também chegou ao dia do evento, então além tomar um pouco de chuva saindo do carro, o evento atrasou 1h.

Logo que cheguei, fiz o credenciamento, os itens do evento foram bons, caderneta, caneta, porta itens, crachá e principalmente a bolinha anti-stress.

Também enalteço o café da [Brasitália](https://www.brasitaliacafe.com.br/) que estava bem bom e sustentando os devs de ressaca do deploy da sexta.

Durante as palestras, fiquei a maior parte do tempo acompanhado do [Gabriel Vivian](https://www.linkedin.com/in/gabrielvivian/) e do [Vicenzo Scalvi](https://www.linkedin.com/in/vicenzo-scalvi/)

# Segurança de Software Depois do Momento Mythos

Começando com o Fábio Olivé Leite, que trabalha na Red Hat a cerca de 20 anos, e atualmente está na área de segurança.

Já dando ponta, ele nos mostrou como a IA expôs muitas vulnerabilidades de uma vez, e como hoje em dia se um sistema for mal otimizado para ser seguro, ele demora segundos para ser explorado e atacado, principalmente usando o modelo Mythos da Antropic como exemplo.

Também deu dicas de como otimizar as ferramentas que já existiam antes como o Sonar para evitar falsos positivos, quais as diferenças no ambiente empresarial de ter essa estrutura elaborada no DevOps e os pontos positivos e negativos.

Uma das informações que mais agregou para mim foi descobrir a existência das CVE's (Common Vulnerabilities and Exposures), que são mais de 406.000 trechos que podem conter falhas implicitas e explicitas, desde as mais básicas até as mais críticas, como JWT versionado por exemplo. Todas catalogadas e com identificadores, isso vai mudar minha visão para próximos trechos de código.

Além é claro de ressaltar a importância da capacitação dos devs na área de cibersecurity, e com muitos sistemas feitos por IA, essa área tem uma tendência de bombar para os próximos anos.

Foi uma baita aula!

# GitLab e PostgreSQL: operando um dos maiores clusters do mundo

Seguindo para a palestra do Leonardo da Rosa, que nos mostrou um pouco da arquitetura do GitLab (o cara trabalha no GitLab, nossos commits assinaturas implicitas do cara), e curiosamente eu entendi pouca coisa, mas o pouco que entendi me ajudou a desenhar na minha cabeça um pouco de como a plataforma de versionamento realmente funciona.

Conforme um dos slides: "não é um cluster, é um ambiente", o GitLab dedica 103TB de armazenamento para os projetos, sendo 55TB só na main, também utilizando PostgreSQL 17 migrando para o 18.

Deixando 3 lições para levar no dia a dia:

- Otimizaar o básico antes de distribuir os dados;
- Planejar mudanças de banco como mudanças de produção;
- A escala trará novos trade-offs;

Também me trouxe a pesquisa de ir atrás do que é um cluster, aprendendo mais sobre uma das possíveis formas de hospedar sistemas, caso não saiba o que é um, confira [aqui](https://www.opservices.com.br/o-que-e-um-cluster/).

# Como o Nubank faz 1 rollout seguro a cada minuto?

Na sequência, a Francine Pilot trouxe um tema que sempre chama atenção: como colocar mudanças em produção com segurança e sem transformar cada deploy em um momento de tensão. Por mais que o conteúdo apresentado tivesse alguns complementos além do título, seguiu bem a proposta da palestra.

O título já foi uma boa dimensão do desafio. Fazer isso uma vez já exige cuidado, e fazer com frequência pede processos bem pensados e uma cultura que trate segurança como parte do desenvolvimento, não como uma etapa esquecida no final.

Foi uma palestra que me fez pensar em como pequenas decisões ao longo do processo podem fazer diferença para entregar mudanças com mais confiança. Importantíssimo para um dev junior.

# Dev na Gringa sem Filtro!

Depois do almoço, rolou o painel com Gabriela Planezzola Serafim, Rafael Hentz e William Sanches. O próprio título já prometia uma conversa mais direta sobre a experiência de trabalhar como dev fora do Brasil. O Fábio Olivé Leite não estava no cronograma, mas já que aparentemente fez sentido a experiência dele ser encaixada como internacional, ele também participou, melhor para nós!

Achei legal a proposta de falar sobre esse caminho sem deixar tudo com cara de conto de fadas. É um assunto que desperta curiosidade em muita gente, e ouvir diferentes pessoas compartilhando suas perspectivas ajuda a enxergar melhor os desafios e as possibilidades. Foram várias empresas, e a realidade de se adaptar a diferentes culturas e modelos de trabalho também pesa, além da cobrança ser mais alta e mais "exata".

Mirando vagas fora do Brasil, futuramente, foi muito bom conhecer um pouco dessa realidade.

# Tudo que você sempre quis saber sobre RAG

O Rodrigo Branas apresentou o tema de RAG, sigla para Retrieval-Augmented Generation. É um assunto que aparece cada vez mais nas conversas sobre IA, então foi uma boa oportunidade para entender melhor essa abordagem e organizar as ideias sobre como ela se encaixa nesse universo. O interessante mesmo foi ver a estrutura conceitual que ele trouxe sobre como na prática o banco vetorial do RAG funciona.

Saí com vontade de estudar ainda mais sobre o tema e entender onde ele pode ser útil em aplicações do dia a dia, coisa que já venho fazendo com a Milu no meu portfólio, mas o aprimoramento desses temas demora, mas já é algo que eu estou fazendo.

# Influência técnica na prática: do "não" ao próximo passo

Na palestra do Guilherme Strutzki, o assunto foi influência técnica. Gostei especialmente do título, porque mostra que o trabalho de quem desenvolve não é só apontar problemas: também é ajudar o time a encontrar caminhos para seguir em frente.

Saber dizer "não" quando necessário é importante, mas conseguir explicar o motivo e propor um próximo passo torna a conversa muito mais construtiva. É algo que vale para qualquer equipe, não só para quem ocupa um cargo de liderança.

E para mim que futuramente almeijo cargos de liderança, foi muito importante entender dessa perspectiva, principalmente a nível de pessoas e negócios, é algo que eu vejo como o diferencial no que eu posso fazer para ajudar a equipe a alcançar seus objetivos.

# QA na era da IA: quem garante a qualidade quando todo mundo pode gerar testes?

A Larissa Flores trouxe uma questão bem atual: com a IA facilitando a criação de código e testes, como garantir que o resultado realmente tem qualidade?

Gerar testes é uma ajuda, mas não substitui entender o que precisa ser validado. A palestra me fez pensar que o papel de QA continua muito importante, principalmente para questionar cenários, encontrar lacunas e garantir que estamos testando o comportamento certo.

Olhando pela ótica mais humana, aprender a combinar as skills humanas com a IA, tendo noção dos ambientes certos, das possibilidades improváveis de erros, essa palestra trouxe muitos pensamentos sobre as minhas skills de QA que preciso melhorar.

# Engenharia de Plataforma

Para fechar o dia, o Elton Minetto falou sobre Engenharia de Plataforma. Foi um bom tema para encerrar, porque mostra uma parte do trabalho que nem sempre aparece para quem está focado apenas em desenvolver uma funcionalidade, mas que influencia diretamente a experiência dos times de desenvolvimento.

O olhar para um todo no ambiente da solução, não só para um sistema ou serviço específico, as integrações... foi bastante coisa e me senti um pouco perdido, mas dentro do que consegui ententer, tem bastante coisa pra estudar.

# Conclusão

No fim, foi um dia cheio de assuntos diferentes e novas ideias para levar comigo. Algumas palestras me fizeram descobrir temas novos, outras me deram vontade de estudar mais, outras a reestudar e aprimorar o que já tenho comigo, e todas ajudaram a enxergar um pouco melhor o que acontece além do código que escrevemos no dia a dia.

Além do bom networking e coffe breaks que estavam muito bons! Tive a oportunidade de conhecer o [Edir Muller](https://www.linkedin.com/in/edir-muller-70b08b3b/), e trocar uma ideia com ele sobre os mercados que trabalhamos, as tecnologias, e sobre como poderiamos levar o aprendizado pro ambiente de trabalho, super simpático e bom de conversar!

Foi minha primeira vez no Dev Talks, mas com certeza não será a última!

![Alexandre](https://res.cloudinary.com/diizw3dqm/image/upload/v1796480225/dev_talks_nxbwsi.jpg)

![Talk](https://res.cloudinary.com/diizw3dqm/image/upload/v1796480225/security_oibc75.jpg)

![Slides](https://res.cloudinary.com/diizw3dqm/image/upload/v1796480225/database_cnadbd.jpg)

![Networking](https://res.cloudinary.com/diizw3dqm/image/upload/v1796480225/networking_fav7ww.jpg)
