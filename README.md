# web_scraping

let precos = document.querySelectorAll(".price");
let soma = 0;
let quantidade = 0;
let maiorPreco = 0;

for(let i = 0; i < precos.length; i++){
    let valor = precos[i].innerText.replace('R$', '').replace(',','.');
    valor = parseFloat(valor);
    soma = soma + valor;

    if (valor > maiorPreco) {
        maiorPreco = valor;
}
        quantidade++;
}

let media = soma / quantidade;

console.log("Soma: R$"+ soma.toFixed(2));
 Soma: R$1041.00

console.log("Média: R$" + media.toFixed(2));
 Média: R$69.40

console.log("Mais caro: R$" +maiorPreco.toFixed(2));
 Mais caro: R$99.00


 http://capitaesgastronomia.com.br/ site
