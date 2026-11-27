# 基准镜像
# https://hub.docker.com/_/microsoft-dotnet-aspnet/
FROM mcr.microsoft.com/dotnet/aspnet:10.0

# 维护者信息
LABEL description="AspNetCore公共运行容器，通过挂载app目录和entrypoint来启动基于此环境的项目" \
      by="iwenli" \
      maintainer="iwenli<github.com/iwenli>"

# 设置时区
RUN ln -snf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo "Asia/Shanghai" > /etc/timezone

# 安装 System.Drawing 本机依赖及中文字体（文泉驿正黑）
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libc6-dev \
        libgdiplus \
        libx11-dev \
        fontconfig \
        fonts-wqy-zenhei \
    && rm -rf /var/lib/apt/lists/*

# ASP.NET Core 环境配置
ENV ASPNETCORE_URLS=http://+:80 \
    DOTNET_RUNNING_IN_CONTAINER=true

# 设置工作目录
WORKDIR /app
