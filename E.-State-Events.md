### Estado compartido

En esta primera puesta en marcha se muestra una estrategia que nos brinda la posibilidad de compartir un estado entre el parcel y el App Shell.

- La técnica consiste en emitir un evento personalizado desde el parcel con contenido.
- Este evento será escuchado en el App Shell.
- Una vez tengamos acceso al conenido en el App Shell lo mostramos en pantalla. 

_Esta estrategia es algo rudimentaria pero válida en algunos casos_


***

### Captura de estados

A continuación se muestra como capturar dichos estados emitidos desde el parcel.

```ts  
export default () => {
  const [data, setData] = useState({});

  const handleEvent = (detail: any) => {
    setData({ ...detail.detail });
  };

  useEffect(() => {
    window.addEventListener("EVENT_TEST", handleEvent);

    return () => {
      window.removeEventListener("EVENT_TEST", handleEvent);
    };
  }, []);

  useEffect(() => {
    window.addEventListener("EVENT_SEND_PRODUCT", handleEvent);

    return () => {
      window.removeEventListener("EVENT_SEND_PRODUCT", handleEvent);
    };
  }, []);
```



***

### Screenshots

![](https://github.com/pmNiko/mfe-shell/blob/router/images/parcel-render.png?raw=true)


![](https://github.com/pmNiko/mfe-shell/blob/router/images/parcel-render-data.png?raw=true)









