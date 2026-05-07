# azure-pipelines-generic.yml
Standard_ Azure generic pipeline 
==============================================================

trigger:
- develop
- release/*
- main
 
parameters:
 - name: releaseId
   type: string
   displayName: Release WorkItem ID
 
resources:
  repositories:
    - repository: governed-templates
      name: dj-core/governed-templates
      ref: "main"
      type: git
 
variables:
  - name: BRANCH_NAME
    value: $(Build.SourceBranchName)
  - name: VERSION
    value: '1.0.0-SNAPSHOT-$(Build.BuildId)'
 
 
extends:
  template: governed-template/build.yml@governed-templates
  parameters:
      releaseId: ${{ parameters.releaseId }}
      buildStackName: generic
      buildStackParams:
        pool: 'sc-linux'
        archiveType: 'zip' #optional
        folderPathArchive: 'path which needs to be zipped' # optional
        zipArchiveFilePath: include.txt #optional
        TargetPathArtifactory: 'generic-release/' #optionl
        imageListFilePath: 'images.yml' #optional
        promotedImageTag: $(Build.BuildId)
        dockerBuild: true #optional
        dockerRepository: '/tde/ado' #optional  
        dockerFilePaths:   
          - path: '$(Build.Repository.Name)/dtp-credence-client-request-handler-service/Dockerfile'
            imageName: 'dtp-credence-client-request-handler-service'
            imageTag: '$(BRANCH_NAME)-$(Build.BuildId)'
            dockerArguments: '--build-arg version=$(VERSION)'
            dockerBuildContext: '$(Build.Repository.Name)'
          - path: '$(Build.Repository.Name)/dtp-credence-client-controller/Dockerfile'
            imageName: 'dtp-credence-client-controller'
            imageTag: '$(BRANCH_NAME)-$(Build.BuildId)'
            dockerArguments: '--build-arg version=$(VERSION)'
            dockerBuildContext: '$(Build.Repository.Name)'
        deployStackName: 'ansible' #optional
        deploymentFolderName: 'ado-playbooks' #optional
        targetPathArtifactory: 'generic-release' #optional
        binaryPath: './**/target/classes'
        sonarExclusions: './src/test/**/*.java'
        skipEarlyFeedback: true #optional [To skip Early Feedback stage]
        # add the below parameters for creation of helm package and helm upload.
        helmArguments: '$(Build.Repository.Name)/test'
        helmPackageUpload: true
        helmRelativePathArtifactory: 'value/helm/test/api-helm-chart1/'
        calculateImageDigest: true
        preInputFileList: ["helm/Chart.yaml"]
        prevariableList:
          - name : imageTag
            value: $(Build.BuildId)
          - name : chartVersionTag
            value: $(Build.BuildId)
        postinputFileList: ["helm/values.yaml"]
        postvariableList:
          - name : IMAGE_DIGEST
            value: $(DockerImageDigest_genericapp)
