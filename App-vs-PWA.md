A pergunta mais feita ao longo dos anos sobre o MENA é, sem dúvida, **porque é que o MENA não é uma aplicação nativa para o meu telemóvel?**

A resposta é simples: para desenvolver o MENA como aplicação nativa seria necessário desenvolver *n* MENAs diferentes em número igual ao de sistemas operativos que se quisesse suportar, o que não é viável.

Da forma como está implementado, em formato PWA (*progressive web app*, uma página web "instalável"), o MENA é simples de desenvolver e manter e pode ser usado em qualquer sistema que consiga correr um browser como o Edge, Chrome, Firefox ou Safari (entre outros), utilizando uma única versão de código.

Se o MENA fosse uma aplicação nativa e se quisesse suportar, por exemplo, Android, iOS (iPhones) e Windows, seriam necessárias três versões diferentes do MENA, uma escrita em Java/Kotlin para Android, outra em Swift para iOS, e ainda outra em C#/C++ para o Windows.

Dado o custo em termos temporais e de esforço pessoal para aprender cada uma das linguagens de programação e manter cada uma das versões, **não serão, pelo menos num futuro próximo, disponibilizadas aplicações nativas do MENA**.

Infelizmente, esta decisão tem implicações negativas. As aplicações nativas são mais rápidas e cómodas, e parecerem-se mais com o seu sistema operativo, o que torna toda a experiência smartphone mais coerente e agradável. Há também um menor apoio às PWAs (a tecnologia atual do MENA) por parte da Apple, maioritariamente porque as PWAs foram "inventadas" pela Google. (nomeadamente, não há notificações para PWAs em iOS, entre outros "problemas")

A disponibilização de aplicações nativas é uma possibilidade para grandes empresas, com equipas distintas para desenvolver cada uma das versões, mas é atualmente impraticável com o MENA.
