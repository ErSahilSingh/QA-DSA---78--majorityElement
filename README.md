# QA-DSA---78--majorityElement

var majorityElement = function(nums) {
    let cand=null
    let count=0
    for(let i=0;i<nums.length;i++){
       if(count===0){
        cand=nums[i]
       }
        count = count + ((cand === nums[i]) ? 1 : -1);
    }
    return cand
};
