# Sprint 3

## Historias de usuario
| Id | Nombre | Resumen |
|----|--------|---------|
| HU06 | Consultar la información detallada de coleccionista |Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo |

## Apk V3.0
Descargar [aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/h_arias_uniandes_edu_co/ErS4RK7-x4dNo03qYywxU4kBkVYdNwWx_9XyNhFLwVe6wQ?e=mu9EVs)

## Retrospectiva
Video de retrospectiva Sprint 2 [aquí](https://uniandes-my.sharepoint.com/:v:/g/personal/h_arias_uniandes_edu_co/EZU4V9tnRpBHu9MvIjMreBIBNVagid174ECsZo8zrqr9PA?e=xI7U3c)

## Reflexión Sprint 2

Como reflexión del sprint 2, para esta ocasión, dada la curva de aprendizaje de las implementaciones en las historias de usuario del sprint 1, se decidió realizar un seguimiento por Slack/WhatsApp con el fin de determinar el avance de primera mano, dado los compromisos personales de cada uno de los integrantes del equipo. Por otra parte, se decidió actualizar el backlog de tareas con los nuevos ajustes de desempeño y accesibilidad que se tienen que agregar para la entrega final de la aplicación y ver esto reflejado en la grafica de burndownchart para observar el avance de lo planeado versus lo ejecutado y se pueda tener una idea visual de como está el avance del sprint. Para finalizar en temas de desarrollo como acción de mejora y de acuerdo en el equipo, se decidió que antes de crear una solicitud de PR actualizar el feature branch con los últimos cambios que se hayan enviado a la rama develop, además de comunicar por slack a los miembros del equipo si es necesario actualizar localmente cambios enviados a la rama develop.


## Gráfica de velocidad de la iteración 2
Imagen [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/ETazeuoECy5JrqwlGZ0h4QwB4Lf3xFnHNGScd58u6kUvSw?e=3kthUh)


## Diseño de arquitectura
A continuación se agrega el diseño de arquitectura de la aplicación vinilos, la cual puede ser consultada en [este link](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/EbxkKHbpg4ZJj2bfUpCRzioBjpLywBYerOMQbOShbVS-lQ?e=mlQgJJ) y [este link](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/EW5HkACpSqRCt1LQDoVY-Q0BLzn96VpAJyRi0n0vBMhviA?e=DfcRAR)

URL Diagrama de clases [aquí](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sprint2_Moviles.drawio%20(2).png#R7V1bd5s4EP41Pqf7kB4DxpfHJM6lZ5M2bZq02ZccGWRbW4yokB17f%2F1KIMxNwSQBC9y8JDBIaDSSZj59knDHOF2sLwjw5tfYhk5H79rrjjHu6LrWN032j0s2oaTX10PBjCBbJIoFt%2Bg%2FKIRdIV0iG%2FqphBRjhyIvLbSw60KLpmSAEPyUTjbFTrpUD8xgTnBrAScv%2FYFsOg%2BlQ30Qyy8hms2jkrX%2BKHyyAFFiURN%2FDmz8lBAZZx3jlGBMw6vF%2BhQ63HiRXcJ858883SpGoEvLZLAvju0HdDa%2B79590a2z1f3lqH8k3rICzlJUuKP3Hfa%2BE4%2BrTDfCDv3fS67nyQKQGXI7xjF72vXW7C8TBrXl8iOKvfBZL%2FGMwjU9Ag6aiXwWUxiS%2BJ3sasb%2F3yMXOdi%2FcxFwWZsfe56DLEARdiOdWOW8KHUkm5CsZE646lFPikrR8gVGGWy0klZ2LhqWK63zCj33AqZX8A51enA7Y%2FeUQBC9zPeAGz2n8MNfCV2Tj4qr8GbLyIrKt9i7Tu86tVcnafnvlY%2BkeqoAfQUJZW7dOQ4DwjgIGSciPIwdOOW5MEs1dYJoOUUsihknU%2BxSgQ40XdyfgwVyOK64hM4K8rdyzenC4YmiPKLk4J696hQ7mASaGNOhBS2L25US%2FAsmnkyGZs%2FsbrVPxtgoYLJawHVCJGLuBcQLSMmGJRFPja6I%2FwIAmeL2KUYTek%2FI5gkkMRQyIADMbPvmOMazCxHm5SH%2F6z%2Bj6wvranW1sa%2B%2FfPnx63vXOzrSBpKYn2kkaDMQJG4xoXM8wy5wzmLpCcFLFqR5OdxOcZorzNszMPe%2FkNKNaDOwpDjdOM%2Ba1sdLYsECzCLUpQxyQLob2%2FC6FDYUgQ5DGas04Kve7MPDtLKpyspFWjcCz25dZCS4Bsg9tpgREN0kvOVE4kFzMPfFYPJV9Q3d77bCcpwJRBUeF6w%2BwRt4BknFmlqJgsjlNSFuVRF1eumoow3yYUfrS8LOoIKwIx2ZvSaPzHMCZgtu7bpHZeVTTYXoSgmaMgepft3TJf1a7%2Bf7db82ODVqV1w383FdWi%2BjUehpS6IdmJX1qq0cZD0mBGwSCTyMXOon3nzDBfGo2o4iMaqMUYZKzKTPRpdMenYRahC397Yqb%2BgCLZumSLqANF2%2FEV3A7PfSTWpU26RFJmoEJvgMVmgWsM2PwVLGe9gvQ6pUEdEzvqQriegygqS2iK6bKhwNXCP6k2f%2FyMoPbx%2FE2%2Fj1eJ282UQ3Lqvwz%2BgN%2FOYheRNnCu6iXBUit51esF%2FSC%2FYaBTeMlsUaiZWl9VJm5SKtG%2BH%2Bc1PCqZgSPgLmWn36aEMKkOO3mLdZIfgULtCHhE1Qr3FYrfvts4K61KeaR%2FCMQN8%2FASRMe5MQtMO64eprZqV1jyaMyuctqUoH5CJ6A2bKbODP8ZPo0CpVSI2sDyB5Jxl6zyjaavrRzIA605Cseo0koE4z60J1Rl8JqosA2haFBaDuo7kDopWCAnI%2BqiQU0JqFuHpKCJ64eeIWeUg1yAubZ6fZ65nt5xmdDEMzzI6rsB%2BJXJm2q4CsadK%2Bshy0C93vLQTEmsuAT9uAXRhhRGy5Yp1mDCjfBwYWPEYEhV%2BxBGlJaIStLFI1fSfbdhKmcCe%2Bl7bQM5tOmmw4P%2BgCoSU%2B%2FF5C3uV5lltKkDs7xMBs9MyUXxhIArMmDcxGbXRLTy3dMngF3ZIJF4oIl6IVhZYRLroSdFaplduwijZQO9RSzKZWONTqbxplG5fkHUXJMnLcNOVbpnLMXFmLNmvDn95kCJxlN0Mk1GIMHJOb2w1pzmS5eB7k75ETSjFA99dpDV9CwDbI3u90Z0h33loEQtf%2FROFCGecY6BF0dFUauGCGVrw3AN6lE737EOdQ25XnInLT3C%2B52eRYkwoxj4iNlBbHmSmC%2FAQpT%2FV948GWaM162RzbzDvsULzV49LYPSylW55HtY1KJczG63F2ryzOrpw7eNWWtWGmwUda8a7FHenr2bXY6G3vO7cAtM07%2B9CBFoW2ILeD5NdLCiYOlPPiKQvI6e%2FGV5lhv2StxYJzcqVZESpkXiS9FH6IaLCf2Ts90CRocLjPsKMrOWm4%2F5XusnvsK19yfRsoULPQ%2FRoOdv9MX9kmjcZYQ9q0SfvYc0H%2BG7Q2lgMJj%2B%2BtDu18%2BhiuYwv%2BLKrZ%2FqPbH3CCNLODayA7aLfX2VSjdwsnt5Qc28CjqV7ZtrH2ApKjgs8v7YckvsSODYk6uvoEubZ6PdhsgU%2BCbiE9SDCuZajZ4dDMey0ZGNeiQz%2FVnw%2FuNtpvcZI%2B7pbt9VnpbWnhFBh8Bgv4fU33P9TK4YPD1oCnnTCnx%2F2NYJ4VqJDuF1bhmmWrXd%2FRMOP6JB%2BakgI2TasLsenN%2FTRCIa%2B9e%2FpZ%2Bd6hVxHgg%2B4o1eRaV0SxZ8%2Fta2ZhhjdT4FPt6%2FXdw%2F3R1x%2Fzz3fdG3fS%2B3sVbcs5dDqqdO8xhqrIC2nz6Ac6SI1mbfDTGr0S9A162EcUk1o%2FTJY5OsA1DpEap3XCxZlu0SmGEqs1ecSzp31dW9UPfL1pu6gT7SbItmBDVpoSuo1zR7cPBfT19TQCGJn5%2Ba4%2BknwOq77jHFqjyXDeRffFzx3AZ8XlerR6yBijDAbWIhSt7IMzRqOHTHRQUIQ3PoJOHeC3%2BUsYSJDbn1wF3BBP64IFTB417BjnahRBi%2BD3LxRr8gcspw3MrNvRJdS0lJ%2BpLVRHE9Em%2B50sum6e%2B0n%2B3Z%2FPKVlqTY6mbJ1r8i4li7ehbxHkBb8gI1eiWn68pFoTROic9WOFlgmOaYgPBnTMk4453mPhHnPJzIORG8JGo58ywuH5%2FdEw7fdHEbLc6fZfATfZbfx7UiF9G%2F8ql3H2Pw%3D%3D) y [aquí](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sprint2_Moviles_Coleccionistas.drawio#R7Vzrd6I4FP9rPGfmg3sEBPWjrX3M2TqvTjvb%2FdITIWp2kDAhWt2%2FfhMI72hpCwJuv7RwScjNzX38cnOxo52vtlcEuMsptqDdUXvWtqNNOqqqGLrO%2FnHKLqD0DTUgLAiyRKOYcIv%2BhYLYE9Q1sqCXakgxtily00QTOw40aYoGCMFP6WZzbKdHdcEC5gi3JrDz1J%2FIosuAOlQHMf0aosUyHFkxRsGTFQgbi5l4S2DhpwRJu%2Bho5wRjGlyttufQ5sIL5RL0u9zzNGKMQIcW6WBdja0HdDG57919Uc2Lzf31yOiKt2yAvRYT7qiGzd535nKW6U7Iwfi95nyerQBZIKejjdnTnrtlfxnRny2ndyl2g2f9xDMKt7QLbLQQ%2FUzGMCTxO9nVgv%2B%2FRw6ysXfnIOCwNR%2B7ro1MQBF2Qp7Y5NywdUibkSxlSTjroSaFoyj5AcMOFtpIJ7sUC8uZVvmE9r2A8eW%2Foz4%2BuJyxc04gCF%2FmucAJn1P44WOC1%2BSjw1N4s2RkQ%2BVX7J2nd57ay5N0%2FPfJh1Q1NYC6gYQyt26Pg4Aw8UPGmQgPExvOeS%2FMWs1tP1rOEYti2tkcO1SgA0UV95dghWyOK66hvYH8rZxzurJ5o7CPGNm%2FZ686xzYmPifafGhC0%2BRypQT%2Fgokns6He13sR98kYGwZMNgu4TZBEzL2CeAUp2bEm4qnWE%2FFfACBd3D7FaELtC9oygSSGggYEgFlEb45jPLsQYV4e8r%2F9PZpemTebm501%2FfLl568fPbfbVQaSmJ9ZJGgxECRuMaFLvMAOsC9i6hnBaxak%2BThcTnGbG8zX0xf3P5DSnVgzsKY4vTh7RevhNTHhAcwi2KUMckD6PLbhczm4UATaDGVs0oCvfLEPT1PKel1SPsR1I%2FBs5CJDwhQgZ2wyISC6S3jLmcSD5mDui8Hkq%2BYbuN9ownKcCcQUHldsPv4beAfJxJo6iQORy21C3Coj6vTTUUcZ5MOOYkjCzqCEsCO1zH6TLfOSgMWKS7tqqyx9q1kjuqoFTemDlF73VYleq0Zer43K4NSoXXFdz8d16by0RqGnKIl2YlJWy5ay33VMCNglGrgYOdRLvPkrJ8RWFVmRsCptlEklZtpno0umPbsIOIjXO5rK6wOI3qAA8hls0MJPTT76ee%2F3GFFkB16G%2B88oXk%2Fi%2FmW76crcv2bU4ZiYBMnuL9Hfv3ngN3%2Fo4e1km3w42Ym7Qg5NHuYKOjSl3wiPZvRGKUUZjPSDHi3bXump5bo0qbD6tUS1WHlifXlIqcsLledZpTAq0Yl8GMuEpaGesfpAy0WvjOGXsJxNOkzLbXEYILehSTG5hYCYy3sEn8RpbWsTEWY4JS9oesNUZwIoPwIDKx7T%2FPFvkEfTlEgUETlkOH0nS7oHLZyZ56bltCfl3mTxeb4iRML48HsNufrzXreUIGfxUT6RlidG9HRg0GT5eD2PIBStKgih9muJAltEgyAw0MVtFATYdRwD%2BE0YAvaFjiis7AkdJeYKnkUqRRPXpQOVtylBLTiyVCm3IY0wqNfU1KSpKQdNrfqlqe3kRq4oteTR4qUpvjKl4%2BfSVrRZJ56NPoubi4z%2FYwQiHwM81GI8vIkxvTiUKwD6cxM6Al6fQAqQ7d1P84yGj4pw2iDRB7V3mTq7I4o2HJ%2FLrS4ekIPorUkgdLxPFK68Wvnw9b0uDhywQBuuDZHGZ7T8JHdWo0yhk2xnNZDkZpVsmqY8TNHkCJQNPI%2BIGU2Lo88cQV5bz1v92LmwJVwzRVtiizmKZxhvtWlGuYsDpimtBhlVlvOopRru%2BMcmRc%2BBS8%2BQv81v1nMu8Zpt8vE3Y0WXNPyCqSFr2qTj81ws%2FA7NnWlDwuFri0NgEMiDAwexsQlndnwg%2Bj%2BocsxUAwxkxWBHDWtGk40skwwYW8ClKcVsm7m9AHGW8JXgcTbv19i2IKkvjXCGHKt%2BPjxI%2BUHuLaT7OGi134qcUlioMNTzjmsocVyKqlfkuUK00nDXFatmi%2F1WtPP%2FDFbwx5Ye38aKYYPT5oC3nTFvxx2N2P%2FXwEK6oMQ8mERutc%2FrDjM%2BT%2FIhpBSsKUpVaE1tbun%2BwdrK57eepR%2FtvqoIc5Avqjxchakp%2BsEOb67CnCvfpncP991vP5ef73pfnVn%2Fz014anrqqajC2qMN60pcSJdHPVEj1ZpVf6E0%2BgO979DFHmKQqdIPZzPFnSmsxrM6QXFp71C1afYguyMtKs3jnuOdukcTmK4pmNnwLfNoONBmBhiXt4ojHsmC1oE8k6wJEec4jEV%2FamDQUNPIYKTnN8DqSPIZZ3VVuEqjE%2BRcUY%2BVsDuBn8Nq2ndwJZiMNspgYyVE1%2FV9%2B9Zok0l85SECHjeicxt4XuUmVGFxk0h4f3JqSBvxtg5YweRHIh3tsqnZo1bb%2B0DP2rsqSRLLEibDqnLE4caw4faexbnNM%2Fvk3%2BPZesFRKzLwgqNTaEN3iZ0aWYArpj6Fhm%2B1gxllErIj2U8ESes1ey8HFOw2%2FqXbIHEX%2F16wdvEf)



## Diagrama de contexto
Diagrama de contexto modificado con los cambios comprometidos para el sprint 3 [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/h_arias_uniandes_edu_co/ETuV076OUPxEjmlUzyHNsdgBxEYGM2u9OqqdAjwWJPvZow?e=hhVLJf)

## Modelo de datos
Modelo de datos con las entidades adicionadas durante el sprint 3 [aquí](https://uniandes-my.sharepoint.com/personal/h_arias_uniandes_edu_co/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fh%5Farias%5Funiandes%5Fedu%5Fco%2FDocuments%2Fingenieria%2Dde%2Dsoftware%2Dpara%2Daplicaciones%2Dmoviles%2FGrupo%5F20%2FModelo%5FDatos%2Epng&parent=%2Fpersonal%2Fh%5Farias%5Funiandes%5Fedu%5Fco%2FDocuments%2Fingenieria%2Dde%2Dsoftware%2Dpara%2Daplicaciones%2Dmoviles%2FGrupo%5F20)

## Estrategia de pruebas
Documento estrategia de pruebas Sprint 3 [aquí](https://uniandes-my.sharepoint.com/:w:/r/personal/h_arias_uniandes_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7BCCA8FD81-D0BB-4440-9BC9-6B28BAE61F34%7D&file=estrategia-pruebas.docx&action=default&mobileredirect=true)

## Detalle de las micro-optimizaciones realizadas
Documento [Aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/h_arias_uniandes_edu_co/EWIRucT6t8hKhAowT5632EgB843goBDmwZujnnQCwTmtAw?e=eRZMvj)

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
