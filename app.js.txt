let cart = [];

db.collection("products").onSnapshot(snapshot => {

  const container = document.getElementById("products");
  container.innerHTML = "";

  snapshot.forEach(doc => {
    const p = doc.data();

    container.innerHTML += `
      <div class="card">
        <img src="${p.image}" width="100%">
        <h3>${p.name}</h3>
        <p>${p.price} ر.ع</p>
        <button onclick="addToCart('${doc.id}', ${p.price})">
        إضافة
        </button>
      </div>
    `;
  });

});

function addToCart(id, price){
  cart.push({id, price});
}

function checkout(){

  let total = cart.reduce((a,b)=>a+b.price,0);

  db.collection("orders").add({
    items: cart,
    total: total,
    status: "pending"
  });

  alert("تم الطلب بنجاح");
}