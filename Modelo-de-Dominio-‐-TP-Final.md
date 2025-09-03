Welcome to the App wiki!

![alt](https://github.com/user-attachments/assets/2eee52a4-0421-490c-8a38-1122395eece5)

Pais <<Entity>>:Contiene los datos del pais asociado a una region.

Region <<Entity>>:Contiene los datos relacionados a un destino turistico.

Son entidades con identidad propia, usadas para categorizar destinos turísticos.

DestinoTuristico <<AggregateRoot>>:Encapsula la información de un destino: nombre, ubicación, imagen y calificación general.

ListaSeguimiento <<AggregateRoot>>:Conjunto de destinos turísticos que un usuario sigue. 

Usuario <<AggregateRoot>>:Una persona registrada en el sistema. Contiene sus datos personales, estado, rol, lista de notificaciones y preferencias.

Notificacion <<AggregateRoot>>:Representa mensajes del sistema hacia el usuario. 

ListaDestinos-DestinoTuristico <<ValueObject>>:Conjunto de destinos turísticos que un usuario sigue. 

UsuarioAppService <<Service>>:Casos de uso del sistema relacionados con el usuario.

UsuarioRepository <<Repository>>:Abstracciones de acceso a datos de usuarios.

DestinoTuristicoRepository <<Repository>>:Abstracciones de acceso a datos de destinos turisticos.

NotificacionRepository <<Repository>>:Abstracciones de acceso a datos de notificaciones.

Usuario.estado <<enum>>

Usuario.rol <<enum>>

Notificacion.estado <<enum>>

Preferencias.frecuenciaNotificaciones <<enum>>

Sirven para modelar restricciones fijas del dominio.

Respecto a los bounded-contexts:

(Usuario, UsuarioRepository, UsuarioAppService, Usuario.estado, Usuario.rol)se relacionan por la lógica de gestión de usuarios, autenticación y estados.

(DestinoTurístico, ListaSeguimiento, ListaDestinos-DestinoTurístico, Región, País, DestinoTuristicoRepository)se relacionan por la lógica de administración de destinos, listas y calificaciones.

(Notificación, NotificacionRepository, Notificación.estado, Preferencias.frecuenciaNotificaciones)se relaciona con la gestión de mensajes hacia el usuario y sus preferencias.



