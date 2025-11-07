<template>
  <div class="login-container">
    <div class="background">
      <div class="shape"></div>
      <div class="shape"></div>
    </div>

    <form id="LoginForm" @submit.prevent="login">
      <h3>Login Here</h3>

      <label for="email">Email</label>
      <input type="text" placeholder="Email or Phone" id="email" v-model="email" />

      <label for="password">Password</label>
      <input type="password" placeholder="Password" id="password" v-model="password" />

      <div class="buttons">
        <button type="submit">Enviar</button>
        <button type="button" @click="goToRegister">Registrarse</button>
      </div>

      <div class="social">
        <div class="go"><i class="fab fa-google"></i> Google</div>
        <div class="fb"><i class="fab fa-facebook"></i> Facebook</div>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'LoginForm',
  data() {
    return {
      email: '',
      password: '',
    }
  },
  methods: {
    async login() {
      const payload = {
        email: this.email,
        password: this.password,
      }

      try {
        const res = await this.$axios.post('http://localhost:5231/api/user/signin', payload, {
          headers: { 'Content-Type': 'application/json' },
        })

        console.log('Login exitoso', res.data)

        const token = res.data && (res.data.token || res.data.value || res.data.access_token)
        if (token) {
          localStorage.setItem('jwt', token)
          this.$axios.defaults.headers.common['Authorization'] = `Bearer ${token}`
          console.log('Token guardado en localStorage')
        }
      } catch (err) {
        console.error('Error en login:', err.response ? err.response.data : err.message)
      }
    },
    goToRegister() {
      this.$router.push('/register')
    },
  },
}
</script>

<style scoped>
/* ---------- CONTENEDOR GENERAL ---------- */
.login-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #080710;
  position: relative;
  overflow: hidden;
  padding: 40px 20px;
}

/* ---------- FORMULARIO ---------- */
form {
  width: 100%;
  max-width: 400px;
  background-color: rgba(255, 255, 255, 0.13);
  border-radius: 10px;
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 40px rgba(8, 7, 16, 0.6);
  padding: 40px 35px;
  color: #fff;
}

form * {
  font-family: 'Poppins', sans-serif;
  color: #ffffff;
  letter-spacing: 0.5px;
  outline: none;
  border: none;
}

form h3 {
  font-size: 32px;
  font-weight: 500;
  text-align: center;
  margin-bottom: 30px;
}

/* ---------- CAMPOS ---------- */
label {
  display: block;
  margin-top: 20px;
  font-size: 16px;
  font-weight: 500;
}

input {
  display: block;
  height: 45px;
  width: 100%;
  background-color: rgba(255, 255, 255, 0.07);
  border-radius: 3px;
  padding: 0 10px;
  margin-top: 8px;
  font-size: 14px;
  font-weight: 300;
}

::placeholder {
  color: #e5e5e5;
}

/* ---------- BOTONES ---------- */
.buttons {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}
button {
  flex: 1;
  background-color: #ffffff;
  color: #080710;
  padding: 12px 0;
  font-size: 15px;
  font-weight: 600;
  border-radius: 5px;
  cursor: pointer;
}

/* ---------- REDES SOCIALES ---------- */
.social {
  margin-top: 30px;
  display: flex;
  justify-content: center;
  gap: 25px;
}
.social div {
  width: 150px;
  border-radius: 3px;
  padding: 8px;
  background-color: rgba(255, 255, 255, 0.27);
  color: #eaf0fb;
  text-align: center;
  cursor: pointer;
}
.social div:hover {
  background-color: rgba(255, 255, 255, 0.47);
}
.social i {
  margin-right: 4px;
}

/* ---------- FONDO DECORATIVO ---------- */
.background .shape {
  position: absolute;
  border-radius: 50%;
}
.shape:first-child {
  background: linear-gradient(#1845ad, #23a2f6);
  height: 200px;
  width: 200px;
  top: 10%;
  left: 10%;
}
.shape:last-child {
  background: linear-gradient(to right, #ff512f, #f09819);
  height: 250px;
  width: 250px;
  bottom: 10%;
  right: 10%;
}

/* ---------- RESPONSIVE ---------- */
@media (max-width: 500px) {
  form {
    padding: 30px 25px;
  }
  .buttons {
    flex-direction: column;
  }
  .social {
    flex-direction: column;
    align-items: center;
  }
  .social div {
    width: 100%;
  }
}
</style>
