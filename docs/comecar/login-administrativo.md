# 1. Onde é o login administrativo do WordPress

Todo o trabalho de cadastro e gestão acontece no painel administrativo do WordPress. O site público é apenas a vitrine; o painel é a área de trabalho, acessível somente com usuário e senha.

## Endereço de acesso

O painel fica sempre no mesmo endereço do site, acrescido de /wp-admin ao final. No caso deste projeto:

```
https://teatromusicadosp.com.br/wp-admin
```

Também funciona o endereço https://teatromusicadosp.com.br/wp-login.php, que leva diretamente ao formulário de login. Ambos são equivalentes; o primeiro é mais fácil de memorizar.

{% hint style="warning" %}
Esse dominio é o de produção, enquanto o site estiver em desenvolvimento o dominio utilizado é https://wp.teatromusicadosp.com.br/wp-admin
{% endhint %}

## Como entrar

1. Abra o navegador e digite o endereço do painel na barra de endereços.
2. Informe o nome de usuário (ou o e-mail cadastrado) e a senha.
3. Opcionalmente, marque a caixa “Lembrar-me” para manter a sessão ativa por mais tempo no seu computador pessoal.
4. Clique em “Acessar”. Você será levado ao Painel do WordPress.

{% hint style="success" %}
**Recomendação**

Salve o endereço do painel nos favoritos do navegador. Isso evita erros de digitação e reduz o risco de cair em páginas falsas que imitam telas de login.
{% endhint %}

## Se esquecer a senha

Na própria tela de login existe o link “Perdeu a senha?”. Ao clicar, o sistema pede o e-mail cadastrado e envia um link de redefinição. Se o e-mail não chegar em alguns minutos, verifique a caixa de spam e, persistindo o problema, acione a equipe técnica — o servidor pode não estar configurado para envio de mensagens.

## Como o painel está organizado

Depois do login, a tela se divide em duas áreas principais. À esquerda fica o menu lateral escuro, com todos os recursos do WordPress e do Tainacan. À direita fica a área de conteúdo, que muda conforme o item selecionado no menu.

No menu lateral, os itens nativos do WordPress (Posts, Mídia, Páginas, Comentários, Aparência, Plugins, Usuários, Ferramentas, Configurações) dizem respeito ao site como publicação. O item Tainacan é a porta de entrada para tudo que se refere ao acervo (ver [2. Qual a diferença entre WordPress e Tainacan](02-wordpress-e-tainacan.md)).

{% hint style="warning" %}
**Atenção**

Evite alterar itens em Plugins, Aparência e Configurações sem falar com a equipe técnica. São áreas que afetam o funcionamento do site inteiro, e não apenas os dados do acervo. Para entender o que cada uma faz antes de mexer, veja [3. Onde ficam as configurações do WordPress](03-configuracoes-do-wordpress.md).
{% endhint %}

<figure><img src="../.gitbook/assets/screencapture-wp-teatromusicadosp-com-br-wp-admin-2026-08-28-17_03_46.png" alt=""><figcaption></figcaption></figure>
