
![YS70sDq](https://user-images.githubusercontent.com/72355251/179321200-00b52ef2-e4a8-4d91-a329-5b8efffb4834.gif)

The chars type is a bit confusing. It is an array of chars. It is equivalent to const char* in c++. There is no standalone char type. It is really designed as a representation of constant strings. It is best to put chars in a wrapper class such as SL strings. Especially if you want a pointer to a string since you can not have a pointer to a pointer. Much confuse.