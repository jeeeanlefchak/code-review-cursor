# Projeto Code Review (AI)

Este é um **sistema de code review automatizado com IA** usando o Cursor, organizado para diferentes tecnologias de desenvolvimento.

## 📁 Estrutura do Projeto

O projeto está dividido em pastas por tecnologia:
- **Angular/** - Code review para projetos Angular 2+
- **AngularJS/** - Code review para projetos AngularJS (versão 1.x)
- **DotNet/** - Code review para projetos .NET/C#

## 🎯 Para que serve

Este projeto serve para fazer **revisões automáticas de código** com IA especializada em cada tecnologia. O sistema analisa:

- Bugs e vulnerabilidades
- Problemas de performance
- Padrões de código e convenções
- Code smells e oportunidades de refatoração
- Testes unitários e cobertura
- Segurança e boas práticas
- Conformidade com princípios SOLID, DRY, KISS

## 🚀 Como usar o projeto

### **Opção 1: Para revisar código de um Pull Request**

1. **Obtenha o diff do seu PR:**
   ```bash
   git diff origin/master...origin/sua-branch > pr-changes.patch
   ```

2. **Escolha a pasta da tecnologia** correspondente ao seu projeto:
   - Entre na pasta `Angular`, `AngularJS` ou `DotNet`

3. **Cole o código para revisar** no arquivo `Revisar.txt` da pasta escolhida

4. **Configure o Cursor** para usar as regras específicas:
   - O arquivo `.cursorrules` de cada pasta já contém as configurações de IA específicas para aquela tecnologia

5. **Execute a revisão** pedindo para o Cursor analisar o conteúdo

### **Opção 2: Para revisar código específico**

1. **Abra a pasta da tecnologia** correspondente no Cursor
2. **Cole seu código** no arquivo `Revisar.txt`
3. **Execute o prompt:** `"Voce e meu agente de code review conforme definido no .cursorrules"`

## 📋 O que a IA vai analisar

A revisão será organizada por prioridade:
- **🔴 Crítico** - Bugs graves, vulnerabilidades de segurança
- **🟠 Alto** - Problemas de performance, code smells importantes
- **🟡 Médio** - Melhorias de estrutura, padrões
- **🟢 Baixo** - Sugestões menores, otimizações

## 💡 Dicas de uso

1. **Use sempre a pasta correta** para sua tecnologia
2. **Mantenha o arquivo `Revisar.txt`** atualizado com o código atual
3. **As regras `.cursorrules`** são específicas para cada tecnologia
4. **Peça revisões incrementais** para códigos muito grandes

## 🚀 Como executar o Code Review (AI)

### **Método 1: Revisar um Pull Request completo**

1. **Abra seu terminal no projeto que quer revisar** e execute:
   ```bash
   git diff origin/master...origin/sua-branch > pr-changes.patch
   ```

2. **Copie o conteúdo do arquivo `pr-changes.patch`**

3. **No Cursor, abra a pasta correspondente à sua tecnologia:**
   - `Angular/` para projetos Angular 2+
   - `AngularJS/` para projetos AngularJS 1.x  
   - `DotNet/` para projetos .NET/C#

4. **Cole o código no arquivo `Revisar.txt`** da pasta escolhida

5. **Execute este prompt exato:**
   ```
   "Voce e meu agente de code review conforme definido no .cursorrules"
   ```

### **Método 2: Revisar código específico**

1. **Abra a pasta da tecnologia no Cursor** (Angular, AngularJS ou DotNet)

2. **Cole seu código diretamente no arquivo `Revisar.txt`**

3. **Execute o prompt:**
   ```
   Analise o código no arquivo Revisar.txt seguindo as regras de code review
   ```

### **Exemplo prático:**

Se você tem um projeto **Angular** e quer revisar uma feature nova:

1. **Terminal:**
   ```bash
   cd seu-projeto-angular
   git diff HEAD~3 > mudancas.patch
   ```

2. **No Cursor:**
   - Abra a pasta `Angular/`
   - Cole o conteúdo de `mudancas.patch` no `Revisar.txt`
   - Execute: `"Voce e meu agente de code review conforme definido no .cursorrules"`

### **O que vai acontecer:**

A IA vai analisar seu código e retornar:
- ✅ **Problemas categorizados** (Crítico, Alto, Médio, Baixo)
- ✅ **Exemplos de código problemático**
- ✅ **Sugestões de correção**
- ✅ **Referências a boas práticas**

### **Dica importante:**
**Sempre use a pasta correta** para sua tecnologia, pois cada uma tem regras específicas de análise no arquivo `.cursorrules`!

---

Este sistema permite ter code reviews consistentes e especializados para cada tecnologia que você trabalha!# code-review-cursor
