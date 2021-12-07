# Sprint 3

## Historias de usuario
| Id | Nombre | Resumen |
|----|--------|---------|
| HU06 | Consultar la información detallada de coleccionista |Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo |

## Apk V3.0
Descargar [aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/h_arias_uniandes_edu_co/Egow1KyNgXhPld8Mqnpm53gBRdEVB5YOZmJxW8M7_W0yYw?e=ZE276u)

## Retrospectiva
Video de retrospectiva Sprint 2 [aquí](https://uniandes-my.sharepoint.com/:v:/g/personal/h_arias_uniandes_edu_co/EZU4V9tnRpBHu9MvIjMreBIBNVagid174ECsZo8zrqr9PA?e=xI7U3c)

## Reflexión Sprint 2

Como reflexión del sprint 2, para esta ocasión, dada la curva de aprendizaje de las implementaciones en las historias de usuario del sprint 1, se decidió realizar un seguimiento por Slack/WhatsApp con el fin de determinar el avance de primera mano, dado los compromisos personales de cada uno de los integrantes del equipo. Por otra parte, se decidió actualizar el backlog de tareas con los nuevos ajustes de desempeño y accesibilidad que se tienen que agregar para la entrega final de la aplicación y ver esto reflejado en la grafica de burndownchart para observar el avance de lo planeado versus lo ejecutado y se pueda tener una idea visual de como está el avance del sprint. Para finalizar en temas de desarrollo como acción de mejora y de acuerdo en el equipo, se decidió que antes de crear una solicitud de PR actualizar el feature branch con los últimos cambios que se hayan enviado a la rama develop, además de comunicar por slack a los miembros del equipo si es necesario actualizar localmente cambios enviados a la rama develop.


## Gráfica de velocidad de la iteración 2
Imagen [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/ETazeuoECy5JrqwlGZ0h4QwB4Lf3xFnHNGScd58u6kUvSw?e=3kthUh)


## Diseño de arquitectura
A continuación se agrega el diseño de arquitectura de la aplicación vinilos, la cual puede ser consultada en [este link](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sprint3_Moviles.drawio#R7V1bd5u6Ev41Xqv7wWdxMTZ%2BzLXtOkmbNml6ul%2ByZJBtdjFQIbv2%2FvVHAnGXMbbBCNcvCRISjEajmU8zg9xTbxbr9wh480fXhHZPkcx1T73tKYqsjzXyj9ZswprBUAkrZsgyWaOk4tn6F7JKidUuLRP6mYbYdW1sedlKw3UcaOBMHUDI%2FZ1tNnXt7Fs9MIOFimcD2MXa75aJ52GtroyS%2Bg%2FQms2jN8vDcXhnAaLGbCT%2BHJju71SVetdTb5Dr4vBqsb6BNmVexJew3%2F2WuzFhCDq4Sgfz%2FZX5w7q7fZW%2BfVaMu9Xrh%2FGwz56yAvaSDbinDG3yvGuPkow3jA%2FDX0tK5%2FUCoJnl9NQrclfy1uQvqQxGS%2Bv72PXCe4PUPQzXuA9sa8b6GYRgiJJnkqsZ%2Ff9qOZbt%2Bt8cCzhkzq88z7YMgC3XiWgig%2FOi1lHdBOVr5oiSHklS9Ba5%2BMKog2mtuIOds4mlRCt0QNseQOgKntEeHZTPrnODIIge5nvAie5j%2BO6vFK3pW%2BVDOJozvFcVZ%2BxC04Wm7tLEff9l8FGtknmBsoIIE7VuX4UG4TYwGdfMPNzacEp7uaTV1A6s5dQiVky9nroOZuhAVlj5Hiwsm%2BKKD9BeQfpUSjle2LRR1Ie9OSiTR924tosCStSpbkDDoHzFyP0JU3cmujbQpJj6tI2NDCYZBVynqpjNfQ%2FdBcRoQ5qwu6rE7D8DQBor%2Fk7QhDJgdfMUktBZHWAAZhY%2FObHx5IKZeb7J%2F%2FL3%2BPG98bB62JiPnz9%2F%2F%2Fkief2%2BPOLY%2FNwkQZOAIFZ0EZ67M9cB9l1Se43cJTHS9D2UT0mbB5fOZ8DufyDGGzZnYInd7ORsZa3vLpEBSzALIxcTyAHxbmxDx1I6UQjaBGWssoCvfrbr58llrS0ul1EtBJ6NVWRU8Qgs58ogTLDwJqUtJxwNWoC5e4PJg8Ybqt94wHycCdgQ3hZkPMETaAfOwEQdRInl8kSwW3VYnUHW6sijotmRhxyzM6rB7HBX5kDklXmPwGxBud30qqx9q9kiumoFTWmjjFwPFI5cK8OiXA8bg1Pjbtl1rWjXueNShUJPsRPtzLis1M3loOsVQmCTauC5loP91JOfaEWyquJVxFaVOs65EnPt89Yl155chBQk8x0P5XADoglkQD6BlTULXJNvgd%2F7YiOq7MDrUP85wZM46p%2B3m25M%2FavDNhQT4SDa%2FI%2F1Dwo%2FaOE%2FWlS8Xadv3m5YqZJC45u5igpNHgih0YbSOCMoIxaH2qbR8u1lSalXpXGZNWjFqiXCk8jLj4y47Ck8O4Vi2IhMFM1YzizpWm7Vh1LOeuUWfg3TKVIwrbDFIYDchgZ20asFf7M4bWddEEY0GD9s%2BkCE5hZgGvwCC2rNgvc%2FWD7O1sRMiKsjgrMlnrs9bOFMfC%2FLpy3OdpHZ50OAjHnMjHe%2FlpAKPu31jJHlzP7iD6TjLhEtaxJUnideK2IHWW0KPCiDVvT%2F2sKh%2Bh9prBirf3KdaH9aiJT%2FNqMRG5QtRqNGL8FOjFLVZV07RDlOCFpBkLVyuQsOhFG7S01JLzW5dKk1PzWtxWz4gtKKBy2ZmuozUztyrm1GxYp1Ch2FmzJf%2F1sMIt9MiIHVZTy8SjA9C8fF4O45wHo80F8Y0Anw%2Bm3Aaf%2F1sUhodKsKpQKxPsy6y2XYnZC10fsp39qiwXIs%2FGwgCB3%2FI4YLv1U6AnlviwIHzKwVlYZY4nNSfpY7q3EuxYm3sxpxvLJy3kFTH6YQ2QIlhifciL9ZZNF02PpMLUiz6mmrl40HO0I1EbS5axJFsYPwTi%2FN2HdRsjS5eSDjxnwereTBnT5gUjUCXLtv%2FDi92U5E4pBt8uk3Y1WnNPp2SZA5FSlwXrCFX6GxMWwYRCU6bAJDQx4GHNjGJhrZ6YHoH5DfmMsDGPHSwE5q1oYiL7KcM%2BDKBB7OCGbXltseiLOG7wNPs3n%2F4NomRO25Ea4tx2yfDh9iGsh9hngbBZ3WW7FSilIUdK2ouHSO4pIVrSHNFaEVwVVXIpod1lvxzv8TWMCXNT79GquGDc6bAtp2QrQdVTRs%2F98CCdmEEqPUidxpndfXczqP8wkkF6zJclNoTRE3ab80q3L31rP20O5B6ZejYjplef6lKmulHY7Ov5zKXx6%2F%2FXjtf%2Fk%2B%2F%2FRNenImg%2F%2BuoqjpubuiKkuPqrfluOBOj3Kmi1QVK%2F9CFvrTvK%2FQc32LQKZGP5nNJXdmsBr16oTJpVJZtmk%2BkN3jJpUWcc%2Fpou7xAB6XGExseMw4BAfaZAEm6a0sxMOZ0DaQZ5o0xuIChQnrWyAQmOYLAsbPtyt7sly8C66Dy7AnjsuMagR9z3X8Ui9Mo9SGdKZIBCF15welh0oWV421ovtAlWQOlG4sh1kWOrxAl%2Fmp3J1ncIyYaN8P1rBk1HFuZyFHe5P2vhkUesmEejSCCnQB3djA9xtfPg2mhbFQwUenBYcbbeuABUx%2FXtNT79shxKDLUghKyNYGAp%2FCTxgLWksIwoS%2BgSwvOGhSBNbMoIPEEBcEDReZD2AC7dbpad9tfKGgKgWdBgx6LptVjkNvO%2F3ValMxusgxJyZiKHoMhAUP6b%2BnQwwV39oQTKj4dkwssjd3nRZJgAv6GU6V13daw4xzAbEx73A2br58dNzJMQpG%2Ff78tLoZ3P29%2BvW0XD7Id%2F%2B83It9dEGwI3kL%2FFACq5b94dVlXxJD8CUClfF3p9f%2BUDsUXeg1gIuh8Wngfr23PVPtjz6%2BjqXxZNRvMRaei4DtjLtx6d%2FvaKITRNn4VLYTbGaZ9dH1Pmn1vUx4eiQNeuUB6qD0BJFFGEa9DKmodVPzzG8nHTnPB6U8jHMZDDpzKW7LeJClgXpkB0nPSeVxKRJ8ZqqiiG3quJL9JLdaYsVpRVQRQUTH%2BV%2BM2SVx%2B3dQ1ROIqPDY9c85cutywNZBQelThfR3R%2FSFRNwFeM3RztsR9yiLuE977hdXY2kdR9xqVTPXJuBu58CnCIPEhWoY5NBj0pqazu3npp0atOi5Y%2FsGejkG0caj49prUk70GoAsQh9PER%2BQRKzGGwizAToLWwonI%2FFhRhpjbIVsHQQil9OJLqcTJRR09XSio%2FDfSM7iv9OeTsRV%2F%2B2eGb8nNKkRaHA%2BkGgENx4ENGQp90t9Q6n8m6VCh9wh881Ah3aPz8nKjsigliNr4oBaWdZyqFYqR6kDXS1r34yoCf1dUBqlBg6M84Oq0lYkKvIwLpDzAjn%2FcMgZ%2F3qMQJhT7GM%2BwszBWCi6f0JR7lO%2BnNB%2FrfDJ3OXgosvBRQKpNDkfRuEcuabIPJVWx8lFJVF0UVVa8GvPnddjqTDhRXtdtNe5aC%2Bdk3Jdm%2FYiReRSJiebcfojoeEmTr37Pw%3D%3D)

## Diagrama de contexto
Diagrama de contexto modificado con los cambios comprometidos para el sprint 3 [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/ESvm4GptLS1CoZ_UPYQaidEBd_IikHBI5jviYSj01JaZHA?e=BIqqXm)

## Modelo de datos
Modelo de datos con las entidades adicionadas durante el sprint 3 [aquí](https://uniandes-my.sharepoint.com/personal/h_arias_uniandes_edu_co/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fh%5Farias%5Funiandes%5Fedu%5Fco%2FDocuments%2Fingenieria%2Dde%2Dsoftware%2Dpara%2Daplicaciones%2Dmoviles%2FGrupo%5F20%2FModelo%5FDatos%2Epng&parent=%2Fpersonal%2Fh%5Farias%5Funiandes%5Fedu%5Fco%2FDocuments%2Fingenieria%2Dde%2Dsoftware%2Dpara%2Daplicaciones%2Dmoviles%2FGrupo%5F20)

## Estrategia de pruebas
Documento estrategia de pruebas Sprint 3 [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/h_arias_uniandes_edu_co/EfPj8Fsaz4NGhIuA0fwOPRgB3dnVHnIk4ldA7UFi4SwYMQ?e=cGYsxA)

## Aplicación de buenas prácticas
#### Evitar ANRs 
Se incluyo el manejo de coroutines, lo cual nos permite tener nuestros servicios de forma asincrónica, logrando no tener bloqueos en nuestra aplicación en la carga de datos por parte de backend o lentitudes que puede tener el mismo. A si mismo como el Manejo de todos los errores de API en un solo lugar de una mejor manera y Crear interfaces para las clases donde sea necesario.
Por ejemplo : la función getAlbums de la clase MainRepository es una función de suspensión y, por lo tanto, solo una vez que se completa la llamada de red (que se ejecuta en otro hilo, en este caso, el hilo de Dispatchers.IO) (éxito o error), la corrutina se reanuda emitiendo el valor respectivo que se obtiene de la llamada a la red.
#### Accesibilidad
Para las buenas prácticas de accesibilidad, dado el reporte recibido por Accessibility Scanner, se realizaron ajustes sobre el contraste de colores, que se tenían sobre algunos elementos como la barra superior, el texto del input de búsqueda y de label descriptivo que aparecían en las tarjetas de los listados lo cual no se leía de forma rápida por el balance de blancos que se tiene.
De igual forma se asignaron textos alternativos en todas las imágenes de la aplicación, textos de entrada y labels de navegación para permitir que, a través de la lectura de texto a voz, se pueda realizar la navegación.
#### Memoria
Para el consumo de memoria se eliminaron variables innecesarias, asignaciones en ciclos y evitar llamados a librerías, archivos que no se estaban utilizando a lo largo del ciclo de vida de la clase. De igual forma se implementó el uso de cache sobre las listas de álbumes, para evitar los llamados repetitivos al servicio de backend. 


## Detalle de las micro-optimizaciones realizadas
Documento [aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/h_arias_uniandes_edu_co/EWIRucT6t8hKhAowT5632EgB843goBDmwZujnnQCwTmtAw?e=eRZMvj)

## Reporte del perfilamiento de la app
Documento [aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/h_arias_uniandes_edu_co/EVBnP-eUviJHqSPCJzujgi8BKAR6pDDHsvjlmlswlv_yQA?e=M4MFDQ)

## Análisis de accesibilidad
Documento [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/h_arias_uniandes_edu_co/EVKSxSikJ9FPhbOigFcHvJEBe3gj0-tMqbGPxteSptxN2g?e=3NeQmu)

## Análisis de Reporte de pruebas Firebase Test Lab
Documento [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/h_arias_uniandes_edu_co/EQtY8s1CTmRMsUITCSDNr6wBT0F1dYvXkZEWygwd6Wm0oA?e=PYZWOx)

## Reunión de Planeación Semana 7
Video de planeación semana 7  [aquí](https://uniandes-my.sharepoint.com/:v:/g/personal/o_jimenezm_uniandes_edu_co/EQgrKF3FKoRGgZPOuChXvxwBJAr7nwfUjXdsNqkFGzaclQ?e=7I7KNk)

## Reunión de Planeación Semana 8
Video de planeación semana 8 [aquí](https://uniandes-my.sharepoint.com/:v:/g/personal/o_jimenezm_uniandes_edu_co/EXet8dIc-RNNohMHGmMZSfoBp79kCmp_H-6Kp9-PK4pLGQ?e=xh6SVh)
