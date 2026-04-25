function login(){
  firebase.auth().signInWithEmailAndPassword(
    email.value,
    password.value
  ).then(()=>{

    window.location="orders.html";

  }).catch(()=>{
    alert("خطأ");
  });
}