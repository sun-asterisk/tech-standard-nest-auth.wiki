# Installation

Copy files `tech-standard-nest-auth-v0.0.1.tgz` to your project and run:

```bash
yarn add file:../../tech-standard-nest-auth-v0.0.1.tgz
```

to update the library, run:

```bash
yarn remove tech-standard-nest-auth --force && yarn cache clean --force
yarn add file:../../tech-standard-nest-auth-v0.0.1.tgz
```

# Usage

Assuming you have a `User` entity with these fields:

```typescript
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity({ name: 'users' })
export class UserEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'email', unique: true })
  email: string;

  @Column({ name: 'username', unique: true })
  username: string;

  @Column({ name: 'password' })
  password: string;

  // ...other fields
}
```

Then you can use the library like this:

```typescript
import { NestFactory } from '@nestjs/core';
import { TypeOrmModule } from '@nestjs/typeorm';
import { EntitySchema, MixedList } from 'typeorm';
import { DynamicModule, Module } from '@nestjs/common';
import { AuthModule } from 'tech-standard-nest-auth';
import { UserEntity } from './user.entity';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'mysql',
      host: 'localhost',
      port: 3306,
      username: 'root',
      password: '123',
      database: 'auth_lib_poc',
      synchronize: true,
      autoLoadEntities: true,
      logging: false,
      entities: [UserEntity],
    }),
    AuthModule.register<UserEntity>({
      authKey: 'auth_key_with_32_bytes_randomly_',
      typeormUserEntity: UserEntity,
    }),
  ],
  controllers: [],
  providers: [],
})
export class AppModule { }


(async () => (await NestFactory.create(AppModule)).listen(3000))();
```

This will automatically generate routes for authentication and authorization with default settings.