db.collection("orders").onSnapshot(snapshot => {

  const container = document.getElementById("orders");
  container.innerHTML="";

  snapshot.forEach(doc=>{
    const o = doc.data();

    container.innerHTML += `
      <div class="card">
        <p>${o.total} ر.ع</p>
        <button onclick="complete('${doc.id}')">
        تم
        </button>
      </div>
    `;
  });

});

function complete(id){
  db.collection("orders").doc(id).update({
    status:"done"
  });
}