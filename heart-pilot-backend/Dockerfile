FROM maven:3.9-amazoncorretto-21 AS build
WORKDIR /workspace

# 阿里云 Maven 镜像：只镜像 central，parent/依赖都从这里拉
COPY settings.xml /root/.m2/settings.xml

# 依赖层单独一层，配合 cache mount：改代码不会重新下载依赖
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2/repository mvn -q -B -DskipTests dependency:go-offline

COPY src ./src
RUN --mount=type=cache,target=/root/.m2/repository mvn -q -B -DskipTests package

# 运行时 JRE 钉死到 digest（与 Dockerfile.deploy 保持一致），对应 Corretto 21.0.13.1.2。
FROM amazoncorretto:21-alpine@sha256:600e99e39da14b6a909027a924136c423e9334cb7347a8a77d5908bdaa3011b7
WORKDIR /app
RUN addgroup -S heartpilot && adduser -S heartpilot -G heartpilot && mkdir -p /app/data/files && chown -R heartpilot:heartpilot /app
COPY --from=build /workspace/target/heart-pilot-backend-0.0.1-SNAPSHOT.jar app.jar
USER heartpilot
EXPOSE 8123
ENTRYPOINT ["java","-XX:MaxRAMPercentage=75","-jar","/app/app.jar","--spring.profiles.active=prod"]
