Notatki

Baza danych - model:
oddzielny model do każdego obiektu:
object list:
1. Rezerwacja
2. Klienci
3. Apartamenty
4. Cennik

Once we've decided on our models and field, we need to think about the relationships. Django allows you to define relationships that are one to one (OneToOneField), one to many (ForeignKey) and many to many (ManyToManyField).
