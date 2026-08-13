# Claude Skills de Álvaro Cofré

Dos skills para [Claude Code](https://claude.com/claude-code) que uso a diario para
conseguir clientes y armarles el sitio. Están pensadas para negocios locales de Chile,
pero el método sirve igual en cualquier país cambiando la comuna por tu ciudad.

## Qué hay acá

### `pack-webs` — encontrar negocios sin sitio web

Busca negocios en Google Maps por rubro y comuna, se queda con los que **no tienen web**,
revisa su Instagram para confirmarlo y sacar el handle, y te deja una carpeta por negocio
con una landing lista para mostrar.

La idea es simple: llegar con el sitio ya hecho en vez de con una propuesta.

```
"busca estéticas sin web en Ñuñoa"
"quiero un pack de webs para dentistas de Providencia"
```

### `web-cliente` — la landing de un solo archivo

Genera una landing completa en HTML puro, un solo `index.html`, sin frameworks ni build.
Se sube a Vercel y el cliente no paga hosting. Está hecha para impresionar al dueño del
negocio y cerrar la venta, no para ganar premios de diseño.

```
"hazme una landing para esta barbería"
"tengo el instagram de este negocio, créale el sitio"
```

## Cómo se instalan

**Con el CLI de skills:**

```bash
npx skills add Thealvarro/claude-skills
```

**A mano**, que es igual de válido:

```bash
git clone https://github.com/Thealvarro/claude-skills
cp -r claude-skills/skills/* ~/.claude/skills/
```

En Windows, copia las carpetas de `skills/` dentro de `C:\Users\TU_USUARIO\.claude\skills\`.

Reinicia Claude Code y listo. Se activan solas cuando les pides algo que les corresponde,
no hay que invocarlas por nombre.

## Qué necesitas

- Claude Code instalado y andando
- Para `pack-webs`, acceso a búsqueda web desde Claude

## Un aviso honesto

`pack-webs` te va a devolver negocios reales con datos públicos de Google Maps. Úsalo con
criterio: escribirle a alguien ofreciéndole algo que le sirve está bien, mandar cien
mensajes iguales a cien negocios es spam y te va a ir mal.

## Licencia

MIT. Haz lo que quieras con ellas, y si te sirven, cuéntame cómo te fue.

---

Hechas por [Álvaro Cofré](https://alvarocofre.dev) · Desarrollo web en Santiago de Chile
