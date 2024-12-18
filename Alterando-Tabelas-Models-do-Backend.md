## Trabalhando com Migrations (TypeORM)

Este projeto utiliza o TypeORM para gerenciar evoluções de esquema do banco de dados através de migrações. As migrações garantem que alterações no modelo de dados sejam refletidas no banco de forma controlada e reprodutível.

### Passo a Passo para Criar e Aplicar uma Nova Migração

1. **Modifique as Entidades**  
   Faça as mudanças necessárias nas classes de entidade em `Domain/entities`. Por exemplo, para adicionar uma nova coluna à entidade `Montanha`, basta adicionar o novo campo na classe `Montanha`.

2. **Compile o Projeto**  
   Antes de gerar a migração, compile o código:  
   ```bash
   npm run build
   ```
3. **Gerar a Migração**
   Crie uma nova migração baseada nas alterações realizadas:
   ```bash
   npx typeorm migration:create ./src/infrastructure/migrations/NomeDaMigração
   ```


# Quando usar?
Toda mudança nas tabelas e nas entidades (Adicionou campo novo, mudaou pra nullable, mudou a relação, criou um index)


# Como roda meu banco a partir das migrations?
Assim mané:
` npx typeorm migration:run -d ./dist/Infrastructure/config/db.js`

Antes de rodar isso, eu:
1. dei um `npm run build`
2. a partir de qualquer pasta rodei esse comando


Se voce ja tem o BD criado, recomendo apagar e rodar dnv.