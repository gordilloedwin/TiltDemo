docker_build('tiltdemo:dev', '.', dockerfile='Dockerfile')

k8s_yaml('k8s.yaml')

k8s_resource('tiltdemo', port_forwards=8080)