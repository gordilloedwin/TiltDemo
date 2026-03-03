# TiltDemo

Small ASP.NET app deployed to Kubernetes with Tilt.

## Project files (local)

- App source code entry point: `Program.cs`
- Container build steps: `Dockerfile`
- Kubernetes objects: `k8s.yaml`
- Tilt config: `Tiltfile`

## Where is the code in the pod?

In this project, the running pod **does not contain the original `.cs` source files**.

The Docker build publishes the app and copies only published artifacts into the final image:

- Final working directory in the container: `/app`
- App starts from: `dotnet TiltDemo.dll`

That means inside the pod you will mainly find compiled/runtime files (`.dll`, `.json`, etc.), not your editable source code.

## Quick check from your terminal

Get pod name:

```powershell
kubectl get pods -l app=tiltdemo
```

Open a shell in the pod (replace POD_NAME):

```powershell
kubectl exec -it POD_NAME -- sh
```

List files in the app folder:

```sh
ls -la /app
```

You should see `TiltDemo.dll` and related published files.

## How traffic reaches the app

- Container listens on port `8080`
- Kubernetes Service maps `80 -> 8080`
- Tilt port-forward exposes it locally on `8080`

Try:

- `http://localhost:8080/weatherforecast`

## Notes

If you want source files available inside the container for learning/debugging, you would need to copy source into the final image (not recommended for production images). This demo currently follows the common production-style approach: run compiled artifacts only.
