# Personalizar: template Clínica Médica (Mediplus)

## O que é este template

Site de uma página para clínica com várias especialidades, baseado no template gratuito Mediplus Lite (Bootstrap 4 + jQuery), traduzido e reescrito em pt-BR. Não tem build nem backend: o formulário de agendamento abre o WhatsApp com a mensagem pronta. O crédito "Template Mediplus Lite por wpthemesgrid.com" no rodapé fica, porque a licença gratuita pede atribuição.

Arquivos: `index.html` (todo o conteúdo), `style.css` e `css/` (visual), `js/main.js` (slider, contadores, menu), `img/` (fotos e logo), `fonts/` (ícones).

## Checklist de personalização

- [ ] **Nome da clínica:** buscar `Mediplus` no `index.html` e trocar (title, meta description, texto de abertura, rodapé e mensagem do formulário). Não trocar o crédito do template no rodapé.
- [ ] **Logo:** trocar `img/logo.png` (178 x 37 px) pelo logo da clínica.
- [ ] **WhatsApp:** buscar `5585999990009` e trocar em TODOS os links `wa.me` e na linha `var numeroWhats` do `<script>` no fim do `index.html`. Trocar também `(85) 99999-0009` no topo e no rodapé.
- [ ] **Bairro e cidade:** buscar `Meireles` e `Fortaleza`.
- [ ] **Faixa de demonstração:** apagar a `<div class="demo-aviso">` do topo e a frase "Modelo de demonstração..." do rodapé antes de entregar.
- [ ] **Especialidades:** seção `#especialidades` (6 cards) e as opções do `<select id="ag-esp">` do formulário.
- [ ] **Horários:** bloco "Funcionamento" (topo da página) e coluna "Horários" do rodapé. Os dois têm a mesma lista.
- [ ] **Números da faixa azul:** 6 especialidades, 12 médicos, 6 dias, 24 horas. Confirmar com o cliente; nunca inventar número de pacientes ou anos.
- [ ] **Endereço e responsável técnico:** coluna "Onde estamos" do rodapé. Nome e CRM do responsável técnico são obrigatórios.
- [ ] **Redes sociais:** ícones do rodapé (Instagram e Facebook estão com `href="#"`).
- [ ] **Fotos:** trocar as fotos de banco do slider (`img/slider*.jpg`), do espaço (`img/pf*.jpg`) e das dicas (`img/blog*.jpg`) por fotos reais da clínica.
- [ ] **Dicas de saúde:** os 3 posts são só título e resumo, sem página própria. Trocar pelos temas da clínica ou apagar a seção `#dicas`.

## Cuidado com a copy (publicidade médica, regras do CFM)

É proibido prometer cura ou resultado garantido, usar superlativo ("a melhor clínica"), sensacionalismo, comparação com concorrentes e imagens de antes e depois. O texto atual é informativo; mantenha esse tom.

## Checagem final

- [ ] Buscar travessão (U+2014) e meia-risca (U+2013): zero.
- [ ] Buscar `Mediplus`, `5585999990009`, `Meireles`, `Exemplo` e `00000`: só o crédito do template pode sobrar.
- [ ] Abrir em 360 px de largura e conferir que nada estoura.
- [ ] Clicar todos os botões de WhatsApp e enviar o formulário: tem que abrir o número certo com a mensagem pronta.
- [ ] Console do navegador sem erro.
