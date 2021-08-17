In 2020.x. the WebGl html file template changes. Follow these steps after building to make it work. You can also make these changes inside a WebGl Template. See [here](https://docs.unity3d.com/Manual/webgl-templates.html) for information.

1. Navigate to the build files of the project. Find `index.html` and edit the file. 
2. Add `<script src="https://cdn.socket.io/4.0.0/socket.io.js"></script>` per normal in the head of the document.
3. Find the script tag that is inside the body element and insert the labelled statement below
```html
<script>
      var unityInstance; // <--- Add this statement
      var buildUrl = "Build";
      var loaderUrl = buildUrl + "/TestBuild.loader.js";
      var config = {
        dataUrl: buildUrl + "/TestBuild.data.unityweb",
        frameworkUrl: buildUrl + "/TestBuild.framework.js.unityweb",
        codeUrl: buildUrl + "/TestBuild.wasm.unityweb",
        streamingAssetsUrl: "StreamingAssets",
        companyName: "JuegosLudosGames",
        productName: "WebsitePetGame",
        productVersion: "1.0",
      };
...
```
4. Find the following code-block towards the bottom and add the following statement
```javascript
script.onload = () => {
        createUnityInstance(canvas, config, (progress) => {
          progressBarFull.style.width = 100 * progress + "%";
        }).then((unityInstance) => {
	  this.unityInstance = unityInstance; //<--- Add this statement
          loadingBar.style.display = "none";
          fullscreenButton.onclick = () => {
            unityInstance.SetFullscreen(1);
          };
        }).catch((message) => {
          alert(message);
        });
      };
```

It should now work in 2020.x