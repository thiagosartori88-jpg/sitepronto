# 📝 GUIA COMPLETO - COMO EDITAR SEU SITE DA GASTROCLÍNICA

## 📁 ESTRUTURA DE ARQUIVOS

```
gastroclinica-revie/
├── src/
│   ├── App.jsx          ← TODOS OS TEXTOS E CONTEÚDO
│   ├── App.css          ← CORES E ESTILOS
│   └── assets/
│       ├── logo1.jpg    ← LOGO DA CLÍNICA
│       └── robo.png     ← IMAGEM DA CIRURGIA ROBÓTICA
```

---

## 🖼️ COMO TROCAR IMAGENS

### 1. **TROCAR A LOGO**
**Localização:** `src/assets/logo1.jpg`

**Opção A - Substituir arquivo:**
- Substitua o arquivo `logo1.jpg` por sua nova logo
- Mantenha o mesmo nome: `logo1.jpg`

**Opção B - Usar novo arquivo:**
```javascript
// No App.jsx, linha 32, mude:
import logo from './assets/logo1.jpg'
// Para:
import logo from './assets/minha-nova-logo.png'
```

### 2. **TROCAR IMAGEM PRINCIPAL (Cirurgia Robótica)**
**Localização:** `src/assets/robo.png`

**Opção A - Substituir arquivo:**
- Substitua o arquivo `robo.png` por sua nova imagem
- Mantenha o mesmo nome: `robo.png`

**Opção B - Usar novo arquivo:**
```javascript
// No App.jsx, linha 33, mude:
import roboticSurgery from './assets/robo.png'
// Para:
import roboticSurgery from './assets/minha-nova-imagem.jpg'
```

---

## 📝 COMO EDITAR TEXTOS

### 1. **TÍTULO PRINCIPAL**
**Localização:** App.jsx, linhas 184-197

```javascript
// ATUAL:
<h1>Excelência</h1>
<h2>em</h2>
<h3>atendimento e cirurgia</h3>
<h5>em Cuiabá</h5>

// PARA MUDAR:
<h1>SEU NOVO TÍTULO</h1>
<h2>NOVA PALAVRA</h2>
<h3>NOVA ESPECIALIDADE</h3>
<h5>SUA CIDADE</h5>
```

### 2. **DESCRIÇÃO PRINCIPAL**
**Localização:** App.jsx, linhas 203-206

```javascript
// ATUAL:
"Transformamos vidas através da medicina de excelência, 
combinando cirurgia robótica de última geração com cuidado humanizado."

// MUDE PARA SEU TEXTO
```

### 3. **ESPECIALIDADES**
**Localização:** App.jsx, linhas 42-118

```javascript
const specialties = [
  {
    title: "Cirurgia Bariátrica",     // ← MUDE O NOME
    subtitle: "e Metabólica",         // ← MUDE O SUBTÍTULO
    description: "Transformação...",   // ← MUDE A DESCRIÇÃO
    benefits: [                       // ← MUDE OS BENEFÍCIOS
      "Perda de peso sustentável",
      "Melhora do diabetes",
      "Redução de comorbidades"
    ]
  },
  // Adicione mais especialidades aqui...
]
```

### 4. **MÉDICOS DA EQUIPE**
**Localização:** App.jsx, linhas 84-104

```javascript
const doctors = [
  { 
    name: "Dr. Andre do Carmo",           // ← NOME DO MÉDICO
    specialty: "Cirurgião Bariátrico",    // ← ESPECIALIDADE
    experience: "15+ anos",               // ← EXPERIÊNCIA
    procedures: "1000+ cirurgias"         // ← NÚMERO DE CIRURGIAS
  },
  // Adicione mais médicos aqui...
]
```

### 5. **ESTATÍSTICAS**
**Localização:** App.jsx, linhas 120-125

```javascript
const stats = [
  { number: "5000+", label: "Cirurgias Realizadas" },    // ← MUDE OS NÚMEROS
  { number: "98%", label: "Taxa de Sucesso" },           // ← E DESCRIÇÕES
  { number: "15+", label: "Anos de Experiência" },
  { number: "5", label: "Especialistas" }
]
```

### 6. **INFORMAÇÕES DE CONTATO**
**Localização:** App.jsx, linhas 127-133

```javascript
// WHATSAPP:
const handleWhatsApp = () => {
  window.open('https://wa.me/5565996343149', '_blank')  // ← SEU NÚMERO
}

// ENDEREÇO (linhas 450-460):
<p>Av. Marechal Deodoro, 582</p>     // ← SEU ENDEREÇO
<p>Centro, Cuiabá - MT</p>           // ← SUA CIDADE
<p>(65) 3323-9282</p>                // ← SEU TELEFONE
```

### 7. **REDES SOCIAIS**
**Localização:** App.jsx, linha 490

```javascript
// INSTAGRAM:
onClick={() => window.open('https://www.instagram.com/gastroclinicadecuiaba/', '_blank')}
// ← MUDE PARA SEU INSTAGRAM
```

---

## 🎨 COMO MUDAR CORES

### **CORES PRINCIPAIS**
**Localização:** App.css, linhas 52-58

```css
:root {
  --primary: oklch(0.5 0.15 180);     /* ← Cor principal (teal) */
  --accent: oklch(0.6 0.12 180);      /* ← Cor de destaque */
}

/* EXEMPLOS DE OUTRAS CORES: */
/* Azul: oklch(0.5 0.15 240) */
/* Verde: oklch(0.5 0.15 120) */
/* Roxo: oklch(0.5 0.15 300) */
/* Vermelho: oklch(0.5 0.15 0) */
```

---

## ⚡ COMO APLICAR AS MUDANÇAS

### **PASSO A PASSO:**

1. **Edite os arquivos** (App.jsx, App.css, ou imagens)

2. **Faça o build:**
```bash
cd gastroclinica-revie
pnpm run build
```

3. **Republique o site:**
- Use o botão "Publish" que aparece na interface

### **DICA IMPORTANTE:**
- Sempre faça **backup** antes de editar
- Teste localmente antes de publicar
- Edite **um item por vez** para evitar erros

---

## 🔧 EXEMPLOS PRÁTICOS

### **Exemplo 1: Mudar título para "Clínica Médica"**
```javascript
// Linha 184-186:
<h1>Clínica Médica</h1>
<h2>de</h2>
<h3>excelência</h3>
```

### **Exemplo 2: Adicionar novo médico**
```javascript
// Adicione no array doctors:
{ 
  name: "Dra. Maria Silva",
  specialty: "Cardiologista",
  experience: "20+ anos",
  procedures: "2000+ consultas"
}
```

### **Exemplo 3: Mudar cor para azul**
```css
--primary: oklch(0.5 0.15 240);  /* Azul */
```

---

## 📞 PRECISA DE AJUDA?

Se tiver dúvidas ou precisar de ajuda com alguma edição específica, me informe qual parte você quer alterar e eu te ajudo com o código exato!

