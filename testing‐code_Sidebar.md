```javascript
/* eslint-disable no-unused-vars */
const json2csv = require('json-2-csv').json2csv;
const fs = require('fs');
const AWS = require('aws-sdk')
exports.DisableMenu = class DisableMenu {
  constructor(options) {
    this.options = options || {};
  }

  async find(params) {
    return [];
  }

  async get(id, params) {
    return {
      id, text: `A new message with ID: ${id}!`
    };
  }

  async create(data, params) {
    if (Array.isArray(data)) {
      return Promise.all(data.map(current => this.create(current, params)));
    }
  }

  async update(id, data, params) {
    try {
      const updateDisableMenu = await this.options
        .db("template_menu")
        .where({ id: data.id }) // Filter by the ID without single quotes
        .update({ is_disabled: data.is_disabled });

      let record = await this.options.db("template_menu")
        .select("*")
        .where({ id: data.id });

      if (record.length > 0 && !record[0].is_main_menu && record[0].is_disabled) {
        let parentId = record[0].parent_id;
        let currentSubmenu = await this.options.db("template_menu")
          .select("sub_menus")
          .where({ id: parentId });

        if (currentSubmenu.length > 0) {
          let title = record[0].title;

          // Extract the sub_menus array from the result
          const subMenusArray = currentSubmenu[0].sub_menus;

          // Use the filter() method to remove the value
          currentSubmenu = subMenusArray.filter(item => item !== title);

          await this.options.db("template_menu")
            .where({ id: parentId })
            .update({ sub_menus: JSON.stringify(currentSubmenu) });
        }
      } else if (record.length > 0 && !record[0].is_main_menu && !record[0].is_disabled) {
        let parentId = record[0].parent_id;
        let currentSubmenu = await this.options.db("template_menu")
          .select("title")
          .where({ parent_id: parentId }).andWhere({is_disabled : 0}).orderBy('priority','asc');
        let newOrder = [];
        for(let i =0; i < currentSubmenu.length;i++){
          let obj = currentSubmenu[i].title;
          newOrder.push(obj)
        }
        console.log("neworder is:",newOrder)
        if (currentSubmenu.length > 0) {
          let title = record[0].title;

          // Extract the sub_menus array from the result
          // const subMenusArray = currentSubmenu[0].sub_menus;

          // if (!subMenusArray.includes(title)) {
          //   subMenusArray.push(title);
          // }
          await this.options.db("template_menu")
          .where({ id: parentId })
          .update({ 
            sub_menus: JSON.stringify(newOrder) 
          });
        
          // await this.options.db("template_menu")
          //   .where({ id: parentId })
          //   .update({ sub_menus: JSON.stringify(subMenusArray) });
        }
      }

      console.log(`Updated disable_menu value to : ${data.is_disabled} for id: ${data.id}`);
      return {
        status: "success",
        message: "Record updated successfully",
        data: data.is_disabled,
      };
    } catch (error) {
      console.error("Error updating record:", error);
      return {
        status: "Error",
        message: "An error occurred while updating the record",
        error: error.message,
      };
    }

  }

  async patch(id, data, params) {
    return data;
  }

  async remove(id, params) {
    return { id };
  }
};

```