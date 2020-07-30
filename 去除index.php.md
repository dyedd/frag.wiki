在你的nignx配置文件中加

`if (!-e $request_filename) {#添加当前与以下模块  `

   `rewrite  ^/frag/(.*)$  /frag/public/index.php?s=$1  last;  `

   `break;  `

 `}`


注意上面正则的更换！