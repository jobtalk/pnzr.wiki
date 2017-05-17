Pnzrはすでに存在しているELBを利用してServiceを作りデプロイすることもできる。  
Terraformなどで別途ELBを管理している場合に有効な手法である。

# 用意するもの
* 適当なELB
* 適当なTargetGroup

# 設定の書き方
```
{
   "ECS":{
      "Service":{
         "Cluster": "デプロイしたいcluster名",
         "DeploymentConfiguration":{
            "MaximumPercent":200,
            "MinimumHealthyPercent":100
         },
         "DesiredCount":3,
         "LoadBalancers":[
            {
               "ContainerName":"コンテナの名前",
               "ContainerPort":コンテナのポート,
			   "TargetGroupArn": "ターゲットグループのARN"
            }
         ],
         "Role":"ecsServiceRole",
         "ServiceName":"サービスの名前",
         "TaskDefinition":"TaskDefinitionの名前"
      },
      "TaskDefinition":{
         "ContainerDefinitions":[
            {
               "Cpu":0,
               "Essential":true,
               "Image":"docker image の名前",
               "MemoryReservation":512,
               "Name":"コンテナの名前"
            }
         ],
         "Family":"設定の名前",
         "NetworkMode":"bridge",
         "TaskRoleArn": "task role の名前"
      }
   }
}
```