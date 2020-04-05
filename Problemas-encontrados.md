# Conflitos na implementação da estratégia kerberos no modulo passport:
Tal como é sabido, na área de desenvolvimento de software tudo o que seja acrescento de dependências, implementação de third-parties ou até integração de novos protocolos e formatos, gera conflitos, impasses e "dores de cabeça".
Do mesmo modo, o nosso grupo teve problemas na instalação (por via npm) de módulos kerberos de terceiros para passport, confusos com o abstruso registo de erros, os membros do grupo decidiram experimentar a mesma instalação em máquinas diferentes e a instalação de diferentes outros módulos, foram experimentados:
* kerberos - https://www.npmjs.com/package/kerberos
* simple-kerberos- https://www.npmjs.com/package/simple-kerberos
* passport-kerberos - https://www.npmjs.com/package/passport-kerberos
* node-krb5 - https://www.npmjs.com/package/node-krb5
* passport-negotiate - https://www.npmjs.com/package/passport-negotiate

## Análise do problema
Tendo o resultado sido sempre o mesmo (o fracasso), o assunto mostrou precisar de análise aprofundada.
Futuras pesquisas revelaram que os erros eram provenientes do módulo node-gyp (https://www.npmjs.com/package/node-gyp) que todos os módulos descritos acima utilizavam, e que tinha conflitos com certas versões do phyton e do node js.  
 
## Conclusão e resolução do problema
Na tentativa de resolver este erro, foram então instaladas várias versões de phyton e nodejs e reiniciado o computador tendo este último mostrado-se obrigatório na resolução do erro.
As versões que o grupo utilizou para correto funcionamento e instalação do módulo foram:
1.  Python 3.8 - https://www.python.org/downloads/release/python-380/
2.  Node 10.16.3 - https://nodejs.org/dist/v10.16.3/docs/api/
3.  passport-negotiate 0.1.4 -https://www.npmjs.com/package/passport-negotiate
