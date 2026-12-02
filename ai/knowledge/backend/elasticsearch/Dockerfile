FROM docker.elastic.co/elasticsearch/elasticsearch:8.17.0

# 安装 IK 中文分词插件（8.17.0 对应版本）
RUN echo "y" | bin/elasticsearch-plugin install https://get.infini.cloud/elasticsearch/analysis-ik/8.17.0
