Esto es una prueba

# Estandarización RAEF 
## Listar Datos
* Respuesta Ajax Vista
* Respuesta Ajax Objeto(JSON)

`<div class="row">`
	
	`<div class="col-md-12">`
		`<table class="table" style="width:100%">`
			`<thead>`
				`<tr>`
					`<th>IdProducto</th>`
					`<th>Nombre Producto</th>`
				`</tr>`
			`</thead>`
			
			`<tbody>`
				`<?php`
				`if(isset($getProductos)){`
					`foreach ($getProductos as $key => $p) {`
					`?>`
				`<tr>`
					`<td><?=$p->codigo;?></td>`
					`<td><?=$p->NombreProducto;?></td>`
					`<td></td>`
				`</tr>`


					`<?php`
					`}`
				`}`

				`?>`
			`</tbody>`
		`</table>`
	`</div>`
`</div>`