arquitectura MVC
La arquitectura que dará calidad a la aplicación es MVC


               Tecnologia html, js   |      Tecnologia PHP 
                ------------------   |   --------------      --------------------------------
                -      View      - <-|-> - Controller - <--> -             Model            -
                ------------------   |   --------------      -  ---------------  ------------
                                                             -  -Transaccional-  - Prestamo -
                                                             -  ---------------  ------------
                                                             -         |               |    -
                                                             -         -----------------    -
                                                             -------------------|------------
                                                                                |
                                                                               (_)<-BD

Entre View y controller podría ir un JSON o un array o web service que conecte ambas partes