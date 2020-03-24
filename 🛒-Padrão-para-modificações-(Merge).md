O padrão que deve ser seguido pelos desenvolvedores para a criação, modificação ou remoção de código, é a criação de uma branch a partir da ```develop```, após feito as modificações, deve ser atualizada sua branch com a branch ```develop```, em caso de conflitos, devem ser resolvidos, por fim, deve ser criado um Pull Request ou Merge Request.

### 🎢 Pull/Merge Request:

O Pull/Merge Request deve possuir o mesmo nome dado para a branch, ```feature/user-login-persistence```, em casos de alta complexidade no código, é obrigatória a descrição, mas em outros casos é opcional, podendo ser decidido entre a equipe. Em casos de modificações no PR, seja por code review, mudança de regra de negócio, etc... Deve ser adicionado ```WIP: ```, "Work In Progress", na frente do nome do PR:

Exemplo:
```
WIP: feature/user-login-persistence
```

Após devida correção e modificação adicionada no PR, deve ser removido o ```WIP: ``` no nome dado ao PR, retornando ao original.

### 👀 Code Review:

O Code Review é uma prática muito importante entre á equipe em vários, segue o link para saber mais sobre o [Code Review](https://medium.com/trainingcenter/qual-o-real-valor-do-code-review-para-uma-equipe-de-desenvolvimento-f43f894c0a04), deve existir em todos os Pull Request, onde deve ser decidido um número minímo de views ou likes de um PR, a aprovação do equipe em si. Em casos extremos onde é necessária rápida aprovação ou em casos que é necessária a aprovação e o membro está sozinho, é permitida sim, a aprovação do PR sem Views ou Likes, mas o membro estará comprometido em corrigir, caso quebre a aplicação.
